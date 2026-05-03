# Architecture

Single-process Next.js application. Two API routes. One in-memory store. One UI page. That is the whole thing.

## High-level diagram

```mermaid
graph TD
  U[User Browser]
  U -->|"upload PDF"| UP["/api/upload"]
  U -->|"ask question"| CH["/api/chat"]

  UP -->|"buffer"| PP[pdf-parse]
  PP -->|"text"| CK[Chunker]
  CK -->|"chunks"| EM[OpenAI embeddings]
  EM -->|"vectors"| VS[(Vector Store<br/>in-memory)]

  CH -->|"question"| EM2[OpenAI embeddings]
  EM2 -->|"query vector"| VS
  VS -->|"top-k chunks"| LLM[OpenAI gpt-4o-mini]
  LLM -->|"SSE tokens"| U

  classDef ext fill:#a78bfa,stroke:#a78bfa,color:#fff
  class EM,EM2,LLM ext
```

## Components

| Component | File | Responsibility |
|---|---|---|
| Upload route | `app/api/upload/route.ts` | Accept PDF, parse, chunk, embed, store |
| Chat route | `app/api/chat/route.ts` | Embed question, retrieve, stream completion |
| Chunker | `lib/chunker.ts` | Fixed-size chunking with overlap |
| Vector store | `lib/vector-store.ts` | In-memory store, cosine similarity search |
| OpenAI client | `lib/openai.ts` | Single client, single embed helper |
| UI | `app/page.tsx` | Upload form, chat interface, streaming render |

## Indexing flow

```mermaid
sequenceDiagram
  participant U as User
  participant API as /api/upload
  participant PDF as pdf-parse
  participant CK as Chunker
  participant OA as OpenAI Embeddings
  participant VS as Vector Store

  U->>API: POST FormData(file)
  API->>PDF: parse buffer
  PDF-->>API: text
  API->>CK: chunk(text, 1000, 200)
  CK-->>API: string[]
  API->>OA: embed(chunks)
  OA-->>API: number[][]
  API->>VS: clear() then add(chunks)
  API-->>U: 200 { chunks: 47 }
```

## Question-answer flow

```mermaid
sequenceDiagram
  participant U as User
  participant API as /api/chat
  participant OA as OpenAI Embeddings
  participant VS as Vector Store
  participant LLM as OpenAI gpt-4o-mini

  U->>API: POST { question }
  API->>OA: embed([question])
  OA-->>API: number[]
  API->>VS: search(vec, k=5)
  VS-->>API: top-5 chunks
  API->>LLM: streamChat(system, context+question)
  LLM-->>API: token (SSE)
  API-->>U: token (text/plain stream)
  Note over LLM,U: tokens stream until completion
```

## Why each piece

**`pdf-parse`** rather than something heavier like `pdf2pic` or `unstructured` because we only want the text. PDF parsing is messy at the edges, but the simple library handles 95 percent of real-world PDFs.

**Fixed-size chunking** rather than semantic or layout-aware because consistency beats cleverness for a starter. You can swap it later when you have data showing what you actually need.

**In-memory cosine** rather than pgvector or Pinecone because zero infrastructure means you can clone and run in 60 seconds. The migration to a real DB is a 30-line change in one file.

**OpenAI for both embeddings and generation** because using one provider means one billing surface and one rate-limit budget. Ollama / local fallback is a planned addition.

**Streaming responses** because users perceive a streaming answer as faster, even when total time is identical.

## Data shapes

```ts
interface Chunk {
  content: string
  embedding: number[]   // 1536 dims for text-embedding-3-small
  source?: string       // filename
}
```

Indexed in a flat array. Search is O(N · 1536) cosine. Acceptable up to ~10k chunks for sub-100ms search. Beyond that, switch to pgvector with an `ivfflat` or `hnsw` index.

## Failure modes

- **PDF has no extractable text** (scanned image PDFs): `pdf-parse` returns empty. The route returns 400. Add OCR (`tesseract.js` or vision model) if you need scanned-PDF support.
- **OpenAI rate limit on embeddings**: returns 429. Retry with backoff or switch to a tiered key. Not handled in the starter.
- **Token limit exceeded** (very long PDFs with many top-k chunks): the system prompt may overflow context. Reduce `TOP_K` or shorten chunk size.
- **In-memory store lost on server restart**: by design. For persistence, swap the store.

## Deployment topology

```mermaid
graph LR
  CDN[Vercel Edge CDN] -->|static assets| Browser
  Browser -->|API calls| Func[Vercel Serverless Function]
  Func -->|Embeddings + Chat| OAI[OpenAI API]

  classDef vercel fill:#000,stroke:#fff,color:#fff
  class CDN,Func vercel
```

Serverless function. No persistent state. Cold start ~600ms. Warm requests ~200ms baseline plus OpenAI latency.
