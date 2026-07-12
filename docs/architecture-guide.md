# Document Copilot — Architecture Guide

How an analyst's question becomes a cited, grounded answer — and how the SEC filing corpus gets there in the first place. This is the as-built companion to [`architecture.md`](architecture.md) (the target spec): every mechanism below links to the real file and function that implements it, on the `development` branch.

> **Maintenance note for whoever touches this repo next:** this doc goes stale the moment code moves without an update here — that's exactly what happened to its predecessor (`docs/onboarding.md`, removed 2026-07-12: it described the backend/frontend as unwritten scaffolding on a branch that had, in fact, already fully implemented them). If your change touches `chat/`, `retrieval/`, `grounding/`, `assistant/`, the data model, or the frontend chat surface, update the relevant section here in the same PR.

Last verified against a full read of every file under `backend/app`, `backend/ingest`, `frontend/src`, and `data/`: **2026-07-12**.

## Status

Per [`todos.md`](todos.md): Phases 0–7 (foundation, backend scaffold, auth, chat shell, ingestion, retrieval, LLM agent + grounding, trust UI) and Phase 9 (Railway deployment) are fully built. Phase 8 — pilot readiness — has five open items:

- [ ] Smoke-test all 10 example questions from the client brief end-to-end
- [ ] Confirm chat history persists correctly across sessions
- [ ] Confirm ~40-concurrent-user scale assumptions (no hardcoded single-user shortcuts)
- [ ] Basic structured logging (`structlog`) on the backend for debugging failed turns
- [ ] Latency review — confirm streaming starts within a few seconds for typical queries

Everything else — schema, auth, hybrid retrieval, the PydanticAI agent, grounding enforcement, citation UI, and both Railway services — is built.

## Two paths through the system

```mermaid
flowchart LR
    subgraph chat["Chat path — one analyst turn, online"]
        direction LR
        A[Analyst / Browser] --> FE[React SPA]
        FE --> BE[FastAPI /chat/stream]
        BE --> AG[PydanticAI agent + hybrid retrieval]
        AG --> GV[Grounding validator, fail-closed]
        GV --> DB1[(Supabase Postgres)]
    end

    subgraph ingest["Ingestion path — offline, ahead of time"]
        direction LR
        EDGAR[SEC EDGAR] --> DL[download.py]
        DL --> MD[Docling → Markdown + tables]
        MD --> CH[chunk_and_embed]
        CH --> EMB[OpenAI embeddings]
        EMB --> DB2[(document_chunks)]
    end
```

## Repo map

```text
document-copilot/
├── AGENTS.md               build rules — read first
├── backend/                FastAPI service — fully implemented
│   ├── app/                api · auth · chat · assistant · retrieval · grounding · database
│   ├── ingest/              offline chunking / embedding scripts
│   ├── alembic/versions/   4 migrations
│   └── tests/               ~20 test files across chat/retrieval/grounding/ingest
├── frontend/                React SPA — fully implemented
│   └── src/                 pages · components/chat · hooks · lib
├── data/                   SEC EDGAR downloader + Markdown converter
└── docs/                   architecture.md (spec) · architecture-guide.md (this file) · client-brief.md · guides/ · todos.md
```

## Entry points

**Backend** — [`backend/app/main.py`](../backend/app/main.py) builds the FastAPI app, mounts the auth and chat routers, adds CORS from `settings.cors_origins`, and exposes `GET /health`. Locally: `uv run uvicorn app.main:app --reload`. In production, [`backend/Dockerfile`](../backend/Dockerfile) runs the same app bound to Railway's `$PORT`.

**Frontend** — [`frontend/src/main.tsx`](../frontend/src/main.tsx) imports [`@/lib/env`](../frontend/src/lib/env.ts) before anything else, so a missing `VITE_*` variable throws at boot, before a single component renders. [`App.tsx`](../frontend/src/App.tsx) defines the route tree: `/login` and `/signup` behind `PublicRoute`, `/chats` and `/chats/:threadId` behind `ProtectedRoute`.

**Config** is centralized on both sides, never read ad hoc: [`backend/app/config.py`](../backend/app/config.py) (`Settings`, pydantic-settings) and [`frontend/src/lib/env.ts`](../frontend/src/lib/env.ts) (`requireEnv`) — both fail fast rather than silently falling back.

## Chat request flow, step by step

```mermaid
sequenceDiagram
    participant An as Analyst
    participant FE as React SPA
    participant Sup as Supabase Auth
    participant BE as FastAPI
    participant Ag as PydanticAI agent
    participant Ret as Hybrid retrieval
    participant DB as Supabase Postgres
    participant AI as OpenAI

    An->>FE: sign in (email)
    FE->>Sup: authenticate
    An->>FE: open/create thread
    FE->>BE: GET /chat/threads(/messages)
    BE->>Sup: verify JWT (get_current_user)
    BE->>DB: user-scoped read (RLS)
    An->>FE: send message
    FE->>BE: POST /chat/stream (Bearer JWT)
    BE->>Ag: run_turn → run_document_agent
    Ag->>Ret: search_filings (tool call)
    Ret->>DB: semantic + full-text search (parallel)
    DB-->>Ret: ranked chunks
    Ret-->>Ag: fused passages + neighbors
    Ag->>AI: generate GroundedAnswer
    AI-->>Ag: answer + citations
    Ag-->>BE: GroundedAnswer
    BE->>AI: grounding judge (2nd model, per citation)
    BE-->>FE: stream text deltas + citation parts (SSE)
    BE->>DB: persist messages + citations (after stream)
    FE-->>An: render answer, citation chips, source sheet
```

| # | Step | Owning code |
| - | --- | --- |
| 1 | Session check — `ProtectedRoute` reads `useSession()` (Supabase `getSession`/`onAuthStateChange`); no session → redirect `/login` | [`components/ProtectedRoute.tsx`](../frontend/src/components/ProtectedRoute.tsx), [`hooks/useSession.ts`](../frontend/src/hooks/useSession.ts) |
| 2 | Sign in with email — Login/SignUp call `supabase.auth.signInWithPassword`/`signUp` directly; backend not involved yet | [`pages/Login.tsx`](../frontend/src/pages/Login.tsx), [`pages/SignUp.tsx`](../frontend/src/pages/SignUp.tsx) |
| 3 | Load thread list — `ThreadsProvider` → `listThreads()` → `GET /chat/threads`, guarded by `get_current_user` (verifies JWT via Supabase Auth's `get_user`, not local validation), then `ensure_user()` upserts the profile row | [`components/chat/ThreadsProvider.tsx`](../frontend/src/components/chat/ThreadsProvider.tsx), [`app/auth/dependencies.py:46`](../backend/app/auth/dependencies.py), [`app/database/chats.py:62`](../backend/app/database/chats.py) |
| 4 | Open/create thread, load history — guarded by `require_thread_access` (404/403 as appropriate) | [`pages/chat/ChatEmptyPage.tsx`](../frontend/src/pages/chat/ChatEmptyPage.tsx), [`app/database/chats.py:31`](../backend/app/database/chats.py) |
| 5 | Wire streaming client — `useChat` (AI SDK) + `useChatTransport`: injects bearer token per request, tees SSE body to decode `data-status` parts into live pipeline UI | [`pages/chat/ChatThreadPage.tsx:31`](../frontend/src/pages/chat/ChatThreadPage.tsx), [`hooks/useChatTransport.ts:47`](../frontend/src/hooks/useChatTransport.ts) |
| 6 | `POST /chat/stream` re-verifies user + thread access, extracts last user message, builds `DocumentRetriever`, returns `StreamingResponse` wrapping `run_turn()` | [`app/api/chat.py:170`](../backend/app/api/chat.py) |
| 7 | Orchestrator starts turn — emits "analyzing" status, builds `DocumentAgentDeps` (fresh `TurnRegistry` + status callback), runs agent in background thread | [`app/chat/orchestrator.py:46`](../backend/app/chat/orchestrator.py), [`app/assistant/deps.py:31`](../backend/app/assistant/deps.py) |
| 8 | PydanticAI agent runs — model `gpt-5.5` by default, instructions from `instructions.md`, tools `search_filings`/`read_chunks`/`read_chunk`/`read_surrounding_chunks`; every tool call registers retrieved passages into `TurnRegistry` | [`app/assistant/agent.py:45`](../backend/app/assistant/agent.py), [`app/assistant/tools.py`](../backend/app/assistant/tools.py), [`app/assistant/instructions.md`](../backend/app/assistant/instructions.md) |
| 9 | Hybrid retrieval runs (see below) | [`app/retrieval/retriever.py:23`](../backend/app/retrieval/retriever.py) |
| 10 | Structured `GroundedAnswer` returned: answer text with `[n]` markers, citations, `insufficient_evidence` flag | [`app/assistant/outputs.py`](../backend/app/assistant/outputs.py) |
| 11 | Grounding validation, fail-closed (see below) | [`app/grounding/validator.py:149`](../backend/app/grounding/validator.py) |
| 12 | Stream SSE events, then persist only in the `finally` block after the stream completes | [`app/chat/streaming.py:77`](../backend/app/chat/streaming.py), [`app/database/chats.py:212`](../backend/app/database/chats.py) |
| 13 | Render — `AssistantMessage` renders markdown + citation chips; clicking a chip opens `SourcePassageSheet` → `GET /chat/citations/{chunk_id}/context` | [`components/chat/AssistantMessage.tsx`](../frontend/src/components/chat/AssistantMessage.tsx), [`components/chat/SourcePassageSheet.tsx:189`](../frontend/src/components/chat/SourcePassageSheet.tsx), [`app/api/chat.py:144`](../backend/app/api/chat.py) |
| ✕ | Failure path — if grounding fails twice (`MAX_VALIDATION_ATTEMPTS=2`), stream an SSE error instead; nothing persisted | [`app/chat/orchestrator.py:25`](../backend/app/chat/orchestrator.py), [`app/chat/streaming.py:18`](../backend/app/chat/streaming.py) |

## Hybrid retrieval

Every `search_filings` call runs semantic and keyword search in parallel over `document_chunks`, then fuses the two ranked lists.

| Step | What runs | Code |
| --- | --- | --- |
| 1 | Embed the full query (semantic) and extract 3–5 domain keywords with a small LLM (full-text) — in parallel | [`retrieval/embeddings.py`](../backend/app/retrieval/embeddings.py), [`retrieval/keywords.py:241`](../backend/app/retrieval/keywords.py) |
| 2 | Semantic search orders by pgvector cosine distance; full-text search runs `plainto_tsquery` against the generated `search_vector` column, ranked by `ts_rank_cd` — both concurrent on separate DB sessions | [`retrieval/queries.py:59`](../backend/app/retrieval/queries.py), [`retrieval/queries.py:86`](../backend/app/retrieval/queries.py) |
| 3 | Fuse both ranked ID lists with Reciprocal Rank Fusion (`score += 1/(k+rank)`, k=60); sort descending, slice to `top_k=10` | [`retrieval/fusion.py:9`](../backend/app/retrieval/fusion.py) |
| 4 | Hydrate fused chunk IDs to full rows (with parent document), attach neighboring chunks (±1 index, same document) | [`retrieval/retriever.py:57`](../backend/app/retrieval/retriever.py) |
| 5 | Format into bounded, grep-style text for the agent tool response (800 chars/passage, 12,000 chars total) | [`retrieval/types.py:66`](../backend/app/retrieval/types.py) |

Optional `SearchFilters` (ticker, form, fiscal_years) narrow both queries at once. Defaults live in `app/config.py` and are overridable per environment variable (e.g. `RETRIEVAL_TOP_K=15`).

## Grounding & the citation contract

The actual product, per [`client-brief.md`](client-brief.md): "a wrong but confident answer is worse than no answer." [`GroundingValidator.validate`](../backend/app/grounding/validator.py) runs after the agent finishes and is fail-closed.

| # | Check | Fails when |
| - | --- | --- |
| 1 | Non-empty answer | Answer text is blank |
| 2 | Insufficient-evidence contract | `insufficient_evidence=true` with citations, or `false` with zero citations |
| 3 | Registry populated | Citations exist but nothing was retrieved this turn |
| 4 | Citation indices | Not unique, 1-based, and contiguous |
| 5 | Marker alignment | Every `[n]` in the answer text doesn't exactly match a `citation_index` |
| 6 | Chunk allowlist | A citation's `chunk_id` was never retrieved this turn (not in `TurnRegistry`) |
| 7 | LLM grounding judge | A second, separate model (`openai_grounding_model`) decides an excerpt isn't supported by its source chunk |

Check 7 is a second, independent LLM call — the model that wrote the answer doesn't grade its own homework. On failure the orchestrator retries once (`MAX_VALIDATION_ATTEMPTS=2`) before returning a controlled error.

## Ingestion pipeline

Run ahead of time, by a human, to populate the corpus the chat path retrieves from.

| Step | What happens | Code |
| --- | --- | --- |
| 1. Download | `download_filings()` pulls the last 5 10-Ks per ticker (AAPL, MSFT, NVDA, AMZN, GOOGL) from `data.sec.gov`, writes year-partitioned HTML + `manifest.json`. Zero dependency on the backend. | [`data/download.py:50`](../data/download.py) |
| 2. Convert | Docling's `DocumentConverter` turns each filing into Markdown; a hand-written HTML table extractor separately parses financial tables (incl. inline iXBRL facts) and appends a normalized-tables section. | [`data/convert_to_markdown.py:31`](../data/convert_to_markdown.py), [`backend/ingest/sec_tables.py`](../backend/ingest/sec_tables.py) |
| 3. Load metadata | `load_source_documents()` reads the Markdown manifest, upserts one `source_documents` row per filing. Idempotent by default. | [`backend/ingest/load_source_documents.py:40`](../backend/ingest/load_source_documents.py) |
| 4. Chunk, embed, write | `ingest_document()` re-parses HTML with Docling's `HybridChunker` (512-token budget), diverting tables into per-row `table_row` chunks + a `document_tables` record; embeds via OpenAI `text-embedding-3-small` (1536-dim, batches of 100); writes `document_chunks`. | [`backend/ingest/chunk_and_embed.py:94`](../backend/ingest/chunk_and_embed.py), [`backend/ingest/chunking.py:172`](../backend/ingest/chunking.py), [`backend/ingest/embeddings.py:16`](../backend/ingest/embeddings.py) |
| 5. Idempotent / forceable | `--skip-existing` (default) skips already-chunked filings; `--force` deletes a filing's chunks — cascading any `message_citations` pointing at them — before re-chunking. | [`backend/ingest/chunk_and_embed.py:238`](../backend/ingest/chunk_and_embed.py) |

## Data model

Managed entirely through SQLAlchemy models + Alembic (4 migrations) — the Supabase dashboard is never the source of truth.

```mermaid
erDiagram
    USERS ||--o{ CHAT_THREADS : owns
    CHAT_THREADS ||--o{ CHAT_MESSAGES : contains
    CHAT_MESSAGES ||--o{ MESSAGE_CITATIONS : produces
    SOURCE_DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "chunked into"
    SOURCE_DOCUMENTS ||--o{ DOCUMENT_TABLES : "tabled into"
    DOCUMENT_CHUNKS ||--o{ MESSAGE_CITATIONS : "cited by"
```

| Table | Holds | Model |
| --- | --- | --- |
| `users` | One row per Supabase Auth user (`id = auth.users.id`) | [`models/user.py`](../backend/app/database/models/user.py) |
| `chat_threads` | Thread metadata, owner, title, timestamps | [`models/chat_thread.py`](../backend/app/database/models/chat_thread.py) |
| `chat_messages` | User + assistant turns, in order, with AI-SDK `parts` JSONB stored verbatim | [`models/chat_message.py`](../backend/app/database/models/chat_message.py) |
| `message_citations` | Normalized citation rows linked to an assistant message and a chunk | [`models/message_citation.py`](../backend/app/database/models/message_citation.py) |
| `source_documents` | One row per filing — metadata + normalized Markdown | [`models/source_document.py`](../backend/app/database/models/source_document.py) |
| `document_chunks` | Retrieval-ready passage: text, `embedding vector(1536)`, generated `search_vector tsvector`, metadata JSONB | [`models/document_chunk.py`](../backend/app/database/models/document_chunk.py) |
| `document_tables` | Full normalized financial table per filing — **not** in the original architecture spec, added for table fidelity | [`models/document_table.py`](../backend/app/database/models/document_table.py) |

`document_chunks` is where hybrid retrieval reads from both halves at once: `embedding` for pgvector, `search_vector` for full-text.

## Frontend architecture

Plain Vite + React SPA, TypeScript strict — deliberately not Next.js ([`frontend/AGENTS.md`](../frontend/AGENTS.md)). No test suite by design; correctness comes from strict typing plus `tsc --noEmit` and `eslint`.

```text
ChatLayout                        mounts ThreadsProvider, sidebar, header
├── ThreadSidebar                 thread list, new/delete, grouped by recency
└── Outlet
    ├── ChatEmptyPage             example-question suggestions, creates a thread
    └── ChatThreadPage → ChatThreadLoader → ChatThreadView
        ├── MessageList → MessageBubble → AssistantMessage
        ├── CitationChip           (per citation)
        ├── PipelineStatus         (live SSE status while the turn runs)
        └── ChatInput · SourcePassageSheet
```

`lib/http.ts` wraps `fetch` with base URL, timeouts, and a typed `ApiError` (with an `isNetworkError` flag separating CORS/network failures from HTTP errors). `lib/api.ts` layers automatic bearer-token injection on top via `getAccessToken()` — components never touch tokens directly. `lib/chat-errors.ts` classifies any thrown error into a user-facing kind (network / auth / grounding / retrieval / generic).

## Deployment (Railway)

Two Railway services from one repo, Supabase hosted separately (no Railway Postgres). Backend pre-deploy runs `alembic upgrade head` against Supabase's *direct* connection. `docling` and its ML/CUDA dependencies are excluded from the production image (behind the `ingest` extra) — ingestion runs manually from a developer machine, not in the deployed API. The frontend Dockerfile bakes `VITE_*` vars in at build time and serves the static build through Caddy, which answers `/health` ahead of the SPA fallback.

References: [`backend/Dockerfile`](../backend/Dockerfile), [`frontend/Dockerfile`](../frontend/Dockerfile), [`frontend/Caddyfile`](../frontend/Caddyfile), [`guides/railway-deployment.md`](guides/railway-deployment.md)

## Glossary

| Term | Meaning here |
| --- | --- |
| RAG | Retrieval-Augmented Generation — answers grounded in retrieved documents rather than model memory |
| Hybrid retrieval | Combining semantic (vector) and keyword (full-text) search, then merging the results |
| pgvector | Postgres extension storing/querying embedding vectors for semantic search |
| RRF | Reciprocal Rank Fusion — merges two independently ranked lists, favoring items that rank well in both |
| tsvector | Postgres's generated full-text-search column type |
| TurnRegistry | Per-turn allowlist of every chunk actually retrieved — the agent can only cite what's registered here |
| Grounding | The requirement that every claim trace back to a retrieved source passage, enforced fail-closed |
| RLS | Row-Level Security — Postgres feature restricting which rows a DB role can see or write |
| PydanticAI | Typed agent framework giving explicit deps/outputs/tools instead of ad hoc prompt calls |
| AI SDK | Vercel's AI SDK, used here only for its React chat-state and streaming primitives |

---

*Companion visual version (same content, interactive): see the published Architecture Field Guide artifact from this session.*
