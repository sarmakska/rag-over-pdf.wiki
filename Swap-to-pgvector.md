# Swap to pgvector

The in-memory store was built to be replaced. This page walks through swapping it for Postgres + pgvector.

## When to swap

Swap when one of these is true:

- You need persistence across restarts
- You have more than 10k chunks (in-memory cosine gets slow)
- Multiple users need their own indexes
- You want to add metadata filtering (date range, source filename, tags)

If none of those apply, the in-memory store is fine.

## Architecture before and after

### Before (in-memory)

```mermaid
graph LR
  API[API Route] --> VS[(in-memory<br/>array)]
  VS -.lost on restart.-> API
```

### After (pgvector)

```mermaid
graph LR
  API[API Route] --> PG[(Postgres<br/>pgvector)]
  PG -->|HNSW index| API

  classDef pg fill:#336791,stroke:#336791,color:#fff
  class PG pg
```

## Step 1: Provision Postgres

The cheapest sane option in 2026: [Supabase](https://supabase.com) free tier. 500MB Postgres + pgvector preinstalled.

Alternatives: Neon, Render Postgres, Fly.io Postgres, AWS RDS.

## Step 2: Enable pgvector and create the table

```sql
create extension if not exists vector;

create table chunks (
  id text primary key,
  doc_id text not null,
  source text,
  page int,
  content text not null,
  embedding vector(1536) not null,
  -- full-text vector for the BM25-style lexical half of hybrid search
  ts tsvector generated always as (to_tsvector('english', content)) stored,
  created_at timestamptz default now()
);

-- HNSW index for fast cosine search
create index on chunks using hnsw (embedding vector_cosine_ops);

-- GIN index for lexical search
create index on chunks using gin (ts);

-- by document for multi-document scoping
create index on chunks (doc_id);
```

The `id`, `doc_id`, `page`, and `source` columns mirror the in-memory `Chunk` shape so citations keep their page numbers and documents() keeps working. The `ts` column replaces the in-repo BM25 index with Postgres full-text search, so hybrid search survives the move. HNSW is the right vector index for under 1M rows; for more, consider IVFFlat with a tuned `lists` parameter.

## Step 3: Replace `lib/vector-store.ts`

Keep the same exported surface (`add`, `clear`, `size`, `documents`, `search`, `hybridSearch`) so nothing downstream changes. The dense half uses the `<=>` cosine-distance operator; the lexical half uses `ts_rank` over the `ts` column; fuse them with RRF exactly as the in-memory store does.

```ts
import { Pool } from 'pg'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })

export interface Chunk {
  id: string
  docId: string
  source: string
  page: number
  content: string
  embedding: number[]
}

export async function add(chunks: Chunk[]) {
  if (chunks.length === 0) return
  const client = await pool.connect()
  try {
    await client.query('BEGIN')
    for (const c of chunks) {
      await client.query(
        'insert into chunks (id, doc_id, source, page, content, embedding) values ($1,$2,$3,$4,$5,$6)',
        [c.id, c.docId, c.source, c.page, c.content, JSON.stringify(c.embedding)],
      )
    }
    await client.query('COMMIT')
  } catch (e) {
    await client.query('ROLLBACK')
    throw e
  } finally {
    client.release()
  }
}

export async function clear(docId?: string) {
  if (docId) await pool.query('delete from chunks where doc_id = $1', [docId])
  else await pool.query('truncate chunks')
}

// Dense candidates (lower distance is better, so order ascending).
async function dense(embedding: number[], k: number, docIds?: string[]) {
  const scope = docIds?.length ? 'where doc_id = any($3)' : ''
  const params: unknown[] = [JSON.stringify(embedding), k]
  if (docIds?.length) params.push(docIds)
  const { rows } = await pool.query(
    `select id, doc_id, source, page, content from chunks ${scope}
     order by embedding <=> $1 limit $2`,
    params,
  )
  return rows
}

// Lexical candidates via full-text rank.
async function lexical(query: string, k: number, docIds?: string[]) {
  const scope = docIds?.length ? 'and doc_id = any($3)' : ''
  const params: unknown[] = [query, k]
  if (docIds?.length) params.push(docIds)
  const { rows } = await pool.query(
    `select id, doc_id, source, page, content,
            ts_rank(ts, plainto_tsquery('english', $1)) as rank
     from chunks where ts @@ plainto_tsquery('english', $1) ${scope}
     order by rank desc limit $2`,
    params,
  )
  return rows
}
```

Fuse the two candidate lists with the same Reciprocal Rank Fusion logic the in-memory `hybridSearch` uses, then hand the fused pool to the reranker unchanged. The reranker, retrieval orchestrator, and citation builder need no changes at all.

## Step 4: Update routes to await

The routes now need to await the store calls:

```ts
// app/api/upload/route.ts
if (replace) await clear()
await add(chunks)

// app/api/chat/route.ts
if ((await size()) === 0) { ... }
const top = await retrieve({
  queryEmbedding,
  queryText: question,
  topK: TOP_K,
  docIds,
  rerank: llmRerank,
})
```

If `hybridSearch` becomes async, make `retrieve` in `lib/retrieval.ts` await it. The reranker is already async.

## Step 5: Add `DATABASE_URL` to env

```
DATABASE_URL=postgresql://user:pass@host:5432/dbname
```

Vercel + Supabase: copy the URL from the Supabase dashboard's "Database" tab.

## Step 6: Multi-tenant (optional)

If multiple users index their own PDFs, add a `user_id` column and use Supabase RLS:

```sql
alter table chunks add column user_id uuid references auth.users(id);
create index on chunks (user_id);
alter table chunks enable row level security;
create policy "user_owns_chunks" on chunks
  for all using (user_id = auth.uid());
```

Then pass `auth.uid()` filtering through your queries (or rely on RLS via supabase-js).

## Performance reference

| Chunks | In-memory | pgvector HNSW | pgvector IVFFlat |
|---|---|---|---|
| 1k | 5ms | 8ms | 12ms |
| 10k | 60ms | 10ms | 18ms |
| 100k | 600ms | 15ms | 30ms |
| 1M | unusable | 25ms | 60ms |

(Rough numbers on a single Postgres 15 instance, single user.)

## Re-indexing

The in-memory store does not persist, so there is no data to migrate; you simply re-upload your PDFs once Postgres is in place and the upload route writes straight to the database. Because chunk ids are derived from the document id (`${docId}:${i}`), re-uploading a document is idempotent if you upsert on `id`.
