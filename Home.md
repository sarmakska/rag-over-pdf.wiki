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

## How it fits together

There are two pipelines and they share a single in-memory store.

**Indexing.** `POST /api/upload` receives a PDF, extracts its text with `pdf-parse`, normalises whitespace, and splits the text into overlapping fixed-size chunks (`lib/chunker.ts`). Each chunk is embedded in one batched call to the OpenAI embeddings endpoint, and the resulting vectors are written into the store (`lib/vector-store.ts`). The upload route clears the store before each load, so the demo holds one document at a time even though the store API itself supports many.

**Query.** `POST /api/chat` embeds the incoming question with the same model, runs a cosine-similarity search over the stored vectors, and selects the top-k chunks. Those chunks are concatenated into the system prompt as grounding context, and the answer is streamed back token by token from `gpt-4o-mini`. The model is instructed to answer only from the supplied context, which is what keeps responses grounded in the document rather than the open web.

**The seam that matters.** Everything routes through the three-method vector store interface (`add`, `search`, `clear`). The retrieval pipeline never reaches past that interface, so moving from the in-memory index to pgvector, Supabase Vector, Pinecone, or Qdrant is a single-file change. See [Swap-to-pgvector](Swap-to-pgvector) for the full migration.

## Real-world examples

- **Internal knowledge base.** Point it at a folder of policy or process PDFs and let staff ask questions in plain language instead of grepping documents nobody reads. Swap to pgvector so the index survives restarts and add a loop over multiple files.
- **Product documentation chatbot.** Embed your docs and expose `/api/chat` behind a small widget so users get answers grounded in your actual content rather than a model's training data.
- **Contract and report Q and A.** Upload a long PDF and interrogate it ("what is the termination notice period", "summarise section 4") with citations back to the retrieved chunks.
- **Teaching RAG.** Read the four library files end to end. The entire retrieval mechanism is roughly 200 lines with no framework abstraction in the way.

## Troubleshooting

- **`OPENAI_API_KEY is not set` at request time.** The client is constructed lazily so `next build` succeeds without a key, but requests fail without one. Set `OPENAI_API_KEY` in `.env.local` for local runs or in your host's environment for deploys.
- **`PDF has no extractable text`.** The PDF is image-only or scanned. `pdf-parse` extracts embedded text, not pixels. Run the file through OCR first, then upload the text-bearing output.
- **Answers feel thin or miss obvious content.** Retrieval is returning the wrong chunks. Raise `TOP_K` to widen the context, or increase `CHUNK_SIZE` and `CHUNK_OVERLAP` so related sentences stay together. See [Configuration](Configuration).
- **Index is empty after a restart or redeploy.** Expected. The default store is in-memory and clears on restart. Re-upload, or move to pgvector for persistence.
- **`next build` fails on a missing module.** Run `pnpm install` against the committed `pnpm-lock.yaml`. This repo uses pnpm; do not mix in npm or yarn lockfiles.
- **Costs creeping up.** Each question is one embedding call plus one generation call. With the default small models this is well under a penny per question. See [Cost-and-Performance](Cost-and-Performance) for the maths and tuning levers.

## Wiki pages

- [Architecture](Architecture) — indexing and query flow diagrams, component table, failure modes
- [Quick-Start](Quick-Start) — clone, install, configure, first question answered
- [How-RAG-Works](How-RAG-Works) — conceptual explanation of the retrieval pipeline
- [Configuration](Configuration) — all env vars, tuning chunk size and top-k
- [Swap-to-pgvector](Swap-to-pgvector) — SQL schema, migration path from in-memory to Postgres
- [Cost-and-Performance](Cost-and-Performance) — per-question cost breakdown and latency tuning
- [Deployment](Deployment) — Vercel one-click, Fly.io, self-hosted
- [Roadmap](Roadmap) — what is shipped and what is next

## Repository

[github.com/sarmakska/rag-over-pdf](https://github.com/sarmakska/rag-over-pdf)
