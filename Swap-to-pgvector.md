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
  id uuid primary key default gen_random_uuid(),
  source text,
  content text not null,
  embedding vector(1536) not null,
  metadata jsonb,
  created_at timestamptz default now()
);

-- HNSW index for fast cosine search
create index on chunks
using hnsw (embedding vector_cosine_ops);

-- Optional: by source for filtering
create index on chunks (source);
```

HNSW is the right index for under 1M rows in 2026. For 1M+, consider IVFFlat with tuned `lists` parameter.

## Step 3: Replace `lib/vector-store.ts`

```ts
import { Pool } from 'pg'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })

export interface Chunk {
  content: string
  embedding: number[]
  source?: string
}

export async function add(chunks: Chunk[]) {
  if (chunks.length === 0) return
  const client = await pool.connect()
  try {
    await client.query('BEGIN')
    for (const c of chunks) {
      await client.query(
        'insert into chunks (source, content, embedding) values ($1, $2, $3)',
        [c.source, c.content, JSON.stringify(c.embedding)],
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

export async function clear() {
  await pool.query('truncate chunks')
}

export async function size(): Promise<number> {
  const { rows } = await pool.query<{ count: string }>('select count(*) from chunks')
  return parseInt(rows[0].count, 10)
}

export async function search(queryEmbedding: number[], k = 5): Promise<Chunk[]> {
  const { rows } = await pool.query<Chunk>(
    'select source, content from chunks order by embedding <=> $1 limit $2',
    [JSON.stringify(queryEmbedding), k],
  )
  // embedding column not selected to save bandwidth
  return rows.map((r) => ({ ...r, embedding: [] }))
}
```

The `<=>` operator is pgvector's cosine distance. Lower is better (so order ascending).

## Step 4: Update routes to await

The routes now need to await the store calls:

```ts
// app/api/upload/route.ts
await clear()
await add(chunkObjects)

// app/api/chat/route.ts
if (await size() === 0) { ... }
const topChunks = await search(queryEmbedding, TOP_K)
```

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

## Migration script

If you already have data in memory and need to flush it to Postgres:

```ts
// scripts/migrate-to-pg.ts
import { search as oldSearch, size as oldSize } from '../lib/vector-store-old'
import { add as newAdd } from '../lib/vector-store'

const all = oldSearch(new Array(1536).fill(0), oldSize())
await newAdd(all)
```

(In practice the in-memory store didn't persist, so you don't need this.)
