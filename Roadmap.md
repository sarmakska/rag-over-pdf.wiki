# Roadmap

Honest list of what's planned, what's wished, and what's not happening.

## Shipped

- [x] PDF parsing and text extraction
- [x] Fixed-size chunking with overlap
- [x] OpenAI embeddings
- [x] In-memory vector store with cosine similarity
- [x] Streaming chat responses
- [x] Single-page UI for upload + chat
- [x] Vercel one-click deploy
- [x] MIT license, full docs

## Next up (planned, accepting PRs)

- [ ] **Multi-document support in the UI** — store API already handles many, just need UI changes
- [ ] **pgvector adapter as a drop-in** — code is ready in [Swap to pgvector](Swap-to-pgvector), needs to be a proper adapter behind a flag
- [ ] **Citation rendering with chunk IDs** — show which chunks the answer came from
- [ ] **Local embedding option (Ollama)** — for users who don't want to send data to OpenAI
- [ ] **Re-ranker** — cross-encoder over top-20 retrieved chunks. Demonstrably improves quality.

## Wishlist (lower priority)

- [ ] Hybrid search (BM25 + dense)
- [ ] Semantic chunking (split by topic, not character count)
- [ ] Streaming during upload (live progress for big PDFs)
- [ ] Auth + per-user indexes
- [ ] PDF page references in citations
- [ ] OCR for scanned PDFs (via Tesseract or vision model)
- [ ] Custom prompt templates per use case
- [ ] Export Q&A history as JSON or markdown

## Won't ship in this repo

These belong in their own projects:

- **Production multi-tenant SaaS layer** — that's a different product, not a starter
- **Payment / billing** — same
- **Heavy framework dependencies (LangChain, LlamaIndex)** — defeats the point of this being readable
- **Vector database service (Pinecone, Weaviate)** — pgvector covers everything most people need

## How to contribute

1. Pick something from the "Next up" list
2. Open an issue saying "I'm taking this" so two people don't duplicate
3. Fork, branch, push, PR
4. Keep PRs small and focused. One feature per PR.

I do not want PRs that:

- Add a framework dependency (LangChain etc.) without strong justification
- Refactor working code without changing behaviour
- Add a UI library when the inline Tailwind is fine

I will accept PRs that:

- Fix bugs (always welcome)
- Add tests (always welcome)
- Implement something on the "Next up" list
- Improve docs

## Versioning

Semver. Breaking changes (renamed env var, removed API route, changed default behaviour) bump major. New features that don't break existing setups bump minor. Bug fixes bump patch.

Current version: 1.0.0

## Releases

See [Releases on GitHub](https://github.com/sarmakska/rag-over-pdf/releases) for the changelog.
