# VerDrift

**Will upgrading this package break my code?** VerDrift answers that question from real release notes. You ingest changelogs, ask a question in plain English, and get an answer with numbered source citations. If nothing relevant is found, it says so instead of guessing.

It is a retrieval-augmented generation (RAG) project: release notes are chunked, embedded, and stored in Postgres with pgvector. A question retrieves the most similar chunks, and an LLM answers using only those chunks.


## Features

- **Cited answers.** Every answer comes with a numbered source list (package, version, file, similarity score).
- **Refuses when unsure.** Results below a similarity threshold never reach the LLM, which avoids unsupported answers and unnecessary model calls.
- **Package filter.** Restrict a question to one package, or search across everything you've ingested.
- **Provider-agnostic.** Embeddings and the LLM sit behind interfaces. It runs fully free and local with Ollama, and also works with Gemini, OpenAI, or Anthropic.
- **Validated API.** Request bodies and environment config are validated with Zod.
- **Tested.** 12 automated tests run with no network and no database.
- **React UI.** Ask form, cited sources, ingest panel, loading and error states, and cancellation of stale requests.

## How it works

```
POST /api/ingest   chunk  ->  embed  ->  store vectors in Postgres (pgvector)
POST /api/ask      embed question  ->  top-5 similarity search (optional package filter)
                   best match below threshold?  ->  refuse (no LLM call)
                   otherwise  ->  LLM answers from the numbered sources and cites them
```

For the full design, diagrams, and trade-offs, see [docs/Architecture.md](docs/Architecture.md).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express, TypeScript, Zod |
| Database | PostgreSQL + pgvector (HNSW cosine index) |
| AI | OpenAI-compatible embeddings and chat endpoints (default: local Ollama), optional Anthropic |
| Frontend | React, TypeScript, Vite |
| Testing | Vitest, Supertest |
| Infra | Docker Compose (database) |

## Repository layout

```
api/    Express + TypeScript backend (RAG pipeline, REST API, tests, schema)
web/    React + Vite frontend
docs/   Architecture notes and screenshots
```

## Getting started

### Prerequisites

- Node.js 20.6 or newer
- Docker Desktop (for Postgres with pgvector), or a hosted Postgres with pgvector such as Neon
- [Ollama](https://ollama.com) for free local models (or API keys for another provider, see below)

### 1. Pull the local models

```bash
ollama pull nomic-embed-text
ollama pull llama3.2
```

### 2. Start the database

```bash
cd api
docker compose up -d db
```

The schema in `api/schema.sql` is applied automatically the first time the database is created.

### 3. Configure and run the API

```bash
cp .env.example .env        # Windows cmd: copy .env.example .env
npm install
npm run dev
```

The API listens on `http://localhost:3000`. Check `http://localhost:3000/health`.

### 4. Ingest release notes

Save a package's release notes to a file (for example, copied from its GitHub Releases page), then:

```bash
npm run ingest -- <packageName> <version> ./path/to/notes.md
```

You can also paste release notes into the "Add release notes" panel in the UI.

### 5. Ask a question

```bash
curl -X POST http://localhost:3000/api/ask \
  -H "content-type: application/json" \
  -d '{"question":"What breaking changes are in this release?","packageName":"<packageName>"}'
```

On Windows cmd, use `-d "{\"question\":\"...\",\"packageName\":\"...\"}"` or send the request from Postman.

### 6. Run the web app

In a second terminal:

```bash
cd web
npm install
npm run dev
```

Open `http://localhost:5173`. In development, Vite proxies `/api` to the API on port 3000, so no CORS setup is needed.

## Configuration

All settings live in `api/.env` (see `api/.env.example`).

| Variable | Purpose | Default (Ollama) |
|---|---|---|
| `DATABASE_URL` | Postgres connection string | `postgres://verdrift:verdrift@localhost:5432/verdrift` |
| `EMBEDDING_API_URL` | OpenAI-compatible embeddings base URL | `http://localhost:11434/v1` |
| `EMBEDDING_API_KEY` | Key for that endpoint | `ollama` (any non-empty value) |
| `EMBEDDING_MODEL` | Embedding model name | `nomic-embed-text` |
| `LLM_PROVIDER` | `openai` (any OpenAI-compatible chat API) or `anthropic` | `openai` |
| `LLM_API_URL` | Chat base URL (required for `openai`) | `http://localhost:11434/v1` |
| `LLM_API_KEY` | Key for the LLM provider | `ollama` |
| `LLM_MODEL` | Chat model name | `llama3.2` |
| `PORT` | API port | `3000` |

### Changing the embedding model

The vector size is fixed in `api/schema.sql` (`vector(768)` for `nomic-embed-text`). If you switch to a model with a different dimension (for example 1536 for OpenAI `text-embedding-3-small`), change that number, then recreate the database and re-ingest:

```bash
docker compose down -v
docker compose up -d db
```

### Using other providers

- **Gemini (free key):** set `LLM_API_URL` to Gemini's OpenAI-compatible endpoint and use a current Gemini model name. Check Google's docs for current model names and limits.
- **OpenAI:** set the `*_API_URL` values to `https://api.openai.com/v1` and use your key.
- **Anthropic for answers:** set `LLM_PROVIDER=anthropic`, `LLM_API_KEY`, and `LLM_MODEL`.

## API reference

### `GET /health`

Returns `{ "ok": true }`.

### `POST /api/ingest`

```json
{
  "packageName": "libx",
  "version": "5.0.0",
  "source": "CHANGELOG.md",
  "text": "release notes text..."
}
```

Responds `201` with `{ "chunks": 3 }`. `text` can be up to 200,000 characters.

### `POST /api/ask`

```json
{ "question": "Was the legacy callback API removed?", "packageName": "libx" }
```

`question` must be 3 to 1000 characters. `packageName` is optional.

```json
{
  "answer": "The legacy callback API was removed.",
  "sources": [
    { "n": 1, "packageName": "libx", "version": "5.0.0", "source": "CHANGELOG.md", "score": 0.781 }
  ]
}
```

If nothing relevant is found, `sources` is an empty array and `answer` is a refusal message. Invalid bodies return `400` with `{ "error": "validation_error", "issues": [...] }`.

## Testing

```bash
cd api
npm test
```

The 12 tests cover chunking, retrieval ranking (a known breaking change must rank first), refusal without an LLM call, package filtering, HTTP validation, an end-to-end ingest-then-ask flow, and the OpenAI-compatible provider clients (checked against a local mock server). They run with no network access and no database.

## Status and limitations

VerDrift is a working prototype, tested locally with Ollama models.

- No authentication, rate limiting, or user accounts yet.
- Re-ingesting the same document creates duplicate chunks (no deduplication).
- Chunking is character-based and paragraph-aware, not token-aware.
- No retries, timeouts, or batching for provider calls.
- `MIN_SCORE` and the chunk size were set by judgment, not tuned on a labeled evaluation set.
- Small local models sometimes omit the inline `[n]` citations, though the `sources` list is always returned.
- The Docker image for the API and any deployment setup are untested.
- The frontend has no automated tests.

