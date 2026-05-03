# rag-over-pdf

Minimal, production-shaped RAG starter. Upload a PDF, ask questions, get cited answers.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

Upload any PDF. The app chunks it, embeds it, and answers questions about it using only the relevant chunks as context. Streaming, with citations.

This is the cleanest possible end-to-end RAG you can clone, run, and ship in 10 minutes. No vector DB to provision, no Pinecone account, no LangChain weight. Just the moving parts.

## Who this is for

- Teams who have internal PDFs nobody reads and want them searchable.
- Builders prototyping a documentation chatbot grounded in actual content.
- Engineers who want to understand how RAG works under the hood without a framework hiding it.

## Key features

- **In-memory vector store** — zero infrastructure. Swap to pgvector when persistence matters (one file, 30 lines).
- **Streaming answers** — tokens arrive in real time.
- **Top-5 chunk retrieval** — cited context accompanies every answer.
- **Fixed-size chunking** — 1000 chars, 200 overlap. Configurable via env vars.
- **One-click Vercel deploy** — set `OPENAI_API_KEY`, done.

## Stack

Next.js 14 App Router, TypeScript, `pdf-parse`, OpenAI `text-embedding-3-small` + `gpt-4o-mini`, in-memory cosine similarity, Tailwind CSS.

---

## Wiki pages

- [Architecture](Architecture) — indexing and query flow diagrams, component table, failure modes
- [Quick-Start](Quick-Start) — clone, install, configure, first question answered
- [How-RAG-Works](How-RAG-Works) — conceptual explanation of the retrieval pipeline
- [Configuration](Configuration) — all env vars, tuning chunk size and top-k
- [Swap-to-pgvector](Swap-to-pgvector) — SQL schema, migration path from in-memory to Postgres
- [Deployment](Deployment) — Vercel one-click, Fly.io, self-hosted
- [Roadmap](Roadmap) — what is shipped and what is next

## Repository

[github.com/sarmakska/rag-over-pdf](https://github.com/sarmakska/rag-over-pdf)
