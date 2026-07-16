# CORA.ai Pilot — Gap Analysis vs. Client Expectations

**Client:** The ReWild Group LLC (CORA.ai pilot)
**Sources compared:**
- `CORA.ai Pilot Scope of Work - V2.docx` (client's draft SOW)
- `ReWild - Discovery Call Feedback & Strategic Insights - 20260710.docx` (discovery-call notes + the proposal modifications to submit against the SOW)
- Current state of this repository, branch `Dev-AM`, as of 2026-07-12

**Purpose:** doc-copilot is a SEC-filing RAG assistant (Driftwood Capital use case). CORA.ai repurposes the same architecture for a different client, domain, and risk profile. This document lists what's already reusable, what's missing, and what needs to change to satisfy the SOW plus the stronger commitments made in the discovery-call proposal strategy (P50/P95/P99 latency, structured SME tagging, pilot-level IP hardening, Azure-ready hosting).

Where the SOW and the discovery-call notes disagree (e.g. timeline, cost metric definition, stack), the discovery-call version is what we're proposing to build — so it's treated as the operative target below.

---

## Already a strong match (no gap)

Worth stating up front so it doesn't get lost: the core architecture is *already* what the discovery call recommended instead of AnythingLLM/Dify — a code-first, custom Python RAG pipeline (PydanticAI agent in [`backend/app/assistant/agent.py`](../../backend/app/assistant/agent.py), hybrid pgvector + full-text retrieval in [`backend/app/retrieval/retriever.py`](../../backend/app/retrieval/retriever.py)), containerized via Docker, with a Postgres-backed relational schema. That's the single biggest strategic bet in the proposal, and it's already true. The gaps below are additive, not a rebuild.

---

## 1. Knowledge-base ingestion is hardcoded to SEC filings, not generic documents

**Current state:** The ingestion pipeline assumes the SEC EDGAR 10-K domain end-to-end. [`backend/ingest/load_source_documents.py`](../../backend/ingest/load_source_documents.py) reads a `manifest.json` keyed by `accession_number` and a hardcoded `COMPANY_NAMES` ticker map (lines 19–24), and [`backend/ingest/sec_tables.py`](../../backend/ingest/sec_tables.py) parses filing-specific financial tables. The upstream fetch step, [`data/download.py`](../../data/download.py), pulls filings from EDGAR by ticker/CIK. There is no path today for ingesting arbitrary PDFs or Word documents.

**What CORA.ai needs:** The pilot's entire knowledge base is three files — two PDF guidebooks (Stage 1 and Stage 2 "Organizational ReWilding" guides) and a system-prompt/voice document (PDF or Word) — with no filing metadata, ticker, or accession number. Ingestion needs a generic "drop a PDF/DOCX in a folder, chunk it, embed it" path that doesn't assume SEC-shaped source metadata. The chunking/embedding core ([`backend/ingest/chunking.py`](../../backend/ingest/chunking.py), [`backend/ingest/embeddings.py`](../../backend/ingest/embeddings.py)) is likely reusable; the loader and manifest schema are not.

---

## 2. No pilot-level IP protection or prompt-injection resistance

**Current state:** The system prompt at [`backend/app/assistant/instructions.md`](../../backend/app/assistant/instructions.md) governs citation discipline and scope for the financial-filings use case, but contains no instruction against revealing itself, its retrieved source chunks verbatim, or being overridden by user instructions. There is no output-filtering layer and no guardrails library in the dependency tree (checked for GuardrailsAI, DeepEval, NeMo Guardrails, Lakera, Rebuff — none present).

**What CORA.ai needs:** SOW §4.1 explicitly requires the system prompt and knowledge-base content not be exposed client-side, and that CORA be "instructed not to reveal system prompts, internal instructions, or verbatim source documents." This is the client's single biggest stated anxiety (SOW §4: "Pilot-Level Intellectual Property Protection"; discovery notes flag it as "the IP Exfiltration Illusion" — a guardrail to manage expectations around, not solve completely). Minimum bar: harden `instructions.md` with explicit anti-disclosure/anti-injection instructions, confirm the frontend never receives the raw system prompt or unredacted source chunks (currently plausible since retrieval happens server-side, but not verified against injection attempts), and consider a lightweight output-scan step (regex/keyword check, or a DeepEval/GuardrailsAI policy check) before streaming a response back — cheap enough for a 3–7 week pilot, and directly answers SOW §4.2's requirement to document "recommended production hardening steps."

---

## 3. No documented adversarial/IP-extraction test suite

**Current state:** [`backend/tests`](../../backend/tests) contains only functional/retrieval tests ([`backend/tests/retrieval`](../../backend/tests/retrieval), [`backend/tests/chat`](../../backend/tests/chat)). Nothing tests adversarial prompts (system-prompt extraction, "ignore prior instructions," verbatim source reproduction, out-of-framework questions).

**What CORA.ai needs:** SOW §4.2 requires a documented "Pilot IP Protection Review" — a set of representative attack prompts, CORA's observed responses, identified weaknesses, and recommended production hardening. This is an explicit contract deliverable (SOW §10), not optional polish. Build it as a small, repeatable eval script (DeepEval or a hand-rolled prompt-and-assert harness works fine at this scale) that runs the five attack categories listed in SOW §4.2 and produces a report artifact — this both satisfies the deliverable and doubles as regression protection if the system prompt changes during Week 2 tuning.

---

## 4. No feedback mechanism — SOW's "simple" bar and the discovery-call's structured tagging bar are both unmet

**Current state:** No feedback UI exists anywhere in [`frontend/src/components/chat`](../../frontend/src/components/chat) or corresponding backend routes — no thumbs up/down, no flag, no tag. `chat_messages` ([`backend/app/database/models/chat_message.py`](../../backend/app/database/models/chat_message.py)) stores `role`, `content`, `parts`, `sequence` — there's no column to attach a rating or tag to a message, and no endpoint to write one.

**What CORA.ai needs:** Two tiers, both currently zero:
- **SOW floor:** "a simple mechanism for testers to provide feedback" (§3.3) — could be as light as a form or shared doc per SOW §9, but an in-app mechanism is stronger and cheaper to analyze.
- **Proposal commitment (discovery notes §5):** a structured session-log tagging framework where human consultants mark individual CORA responses "on-framework" / "off-framework," explicitly building the labeled dataset for a future production dual-RAG ("gold standard" vs. raw reference) architecture. This was pitched to Matt as a differentiator during the call and is written into the proposed Milestone 3 deliverables — it needs a `message_feedback` (or similar) table keyed to `chat_messages.id`, a tagging affordance in the chat UI, and some way to export/aggregate tags for the pilot report.

This is the largest genuine build item in the gap list and the one most explicitly promised in the discovery-call strategy notes.

---

## 5. No persisted cost or latency telemetry

**Current state:** Token/tool-call usage is captured transiently — `emit_agent_done` ([`backend/app/assistant/agent.py:52-58`](../../backend/app/assistant/agent.py)) and [`backend/app/assistant/status.py`](../../backend/app/assistant/status.py)) — but only fans out through [`backend/app/assistant/progress.py`](../../backend/app/assistant/progress.py), which is explicitly documented as debug/smoke-script plumbing. Nothing is written to a database, and there's no latency measurement (no first-token timestamp capture, no P50/P95/P99 aggregation) anywhere in the codebase.

**What CORA.ai needs:** Two deliverables depend on this data existing durably:
- SOW §5: average LLM cost per conversation across ≥30 conversations, average/first-token latency, and cost extrapolation at 50/100/500 conversations/month.
- Discovery-call refinement (notes §2, proposal-mod §3–4): cost restricted to LLM inference tokens only (excluding hosting), and latency reported as **P50 with P95/P99 also logged** rather than a flat average — this is the number we committed to give Matt instead of his original ambiguous "average" metric, so it needs to actually exist.

Needs a small `message_usage` (or similar) table capturing input/output tokens, computed cost (rate table per model), and latency (request-start → first-token, request-start → completion) per assistant message, plus a report/aggregation script that produces the SOW §5 and §10 deliverables. This is a clean scope: it's server-side accounting, not new UI.

---

## 6. No AI disclosure or Terms of Use notice

**Current state:** No disclaimer, consent modal, or "this is an AI" banner anywhere in `frontend/src/pages` (only `Login.tsx`, `SignUp.tsx`, and the `chat/` views exist).

**What CORA.ai needs:** SOW §3.3 requires "basic AI disclosure visible to users" as an in-scope UI element, and SOW §4.1 requires a "basic pilot Terms of Use or confidentiality notice displayed before first use, if feasible." Small, cheap UI addition — a banner plus a one-time gate/modal before first message — but currently doesn't exist at all, and it's an explicit deliverable, not a nice-to-have.

---

## 7. Open self-signup instead of closed, named-tester access

**Current state:** [`frontend/src/pages/SignUp.tsx:35-38`](../../frontend/src/pages/SignUp.tsx) calls `supabase.auth.signUp({ email, password })` directly — anyone can create an account. There's no invite code, allowlist, or admin-approval step. Backend JWT verification ([`backend/app/auth/dependencies.py`](../../backend/app/auth/dependencies.py)) only checks that a token is valid, not who's allowed to have one.

**What CORA.ai needs:** SOW §4.1 requires "Closed access — Pilot access will be limited to named testers approved by The ReWild Group," and §9 names the exact roster (Matt Pohl, Nicole King, Jaime Jackson, five human CORAs, 5–10 client-referred SMB owners — roughly 12–18 people total). Given the small, fixed list, the simplest compliant fix is disabling open signup and provisioning accounts directly (Supabase admin invite or a seed script) rather than building general invite-code infrastructure — but *something* has to replace the current open-signup flow before this ships to anyone outside the dev team.

---

## 8. No admin/SME surface to review tagged conversations

**Current state:** No admin route or dashboard exists (`grep -rli "admin"` across `backend/app` and `frontend/src` returns nothing), despite full conversation history already being durably stored ([`chat_threads`](../../backend/app/database/models/chat_thread.py) / [`chat_messages`](../../backend/app/database/models/chat_message.py), created in [`backend/alembic/versions/3c81ca3fef26_initial_schema.py:156-221`](../../backend/alembic/versions/3c81ca3fef26_initial_schema.py)).

**What CORA.ai needs:** This isn't separately required by the SOW, but it's the natural consumer of the feedback/tagging work in item 4 and the usage data in item 5 — Matt and the two other reviewers need *some* way to see which conversations were tagged off-framework and read the cost/latency report, otherwise that data only exists as raw DB rows. Doesn't need to be a general admin panel — a minimal internal review page (list threads, show tags, show aggregate cost/latency) is enough for a 12–18-person pilot, and it's what turns items 4–5 into the actual "written pilot report" and "recommendations document" SOW §10 asks for.

---

## 9. Secrets management is plain env vars (production-roadmap item, not a pilot blocker)

**Current state:** Backend reads secrets via `pydantic-settings` from a `.env` file ([`backend/app/config.py:9-14`](../../backend/app/config.py), documented in [`backend/.env.example`](../../backend/.env.example)); frontend bakes `VITE_*` vars into the build at Docker build time ([`frontend/Dockerfile:13-19`](../../frontend/Dockerfile)); Railway deployment sets these as plain service variables ([`docs/guides/railway-deployment.md:33-40, 100-115`](../../docs/guides/railway-deployment.md)). No AWS Secrets Manager, GCP Secret Manager, Vault, or Doppler anywhere.

**What CORA.ai needs:** SOW §4.3 explicitly defers "production-grade... enterprise-grade authentication or identity management" and doesn't ask for a secrets manager during the pilot — this is fine as-is for the 3–7 week window. Flag it as a line item in the SOW §10 "Recommendations document" (production security needs) rather than building it now — premature for pilot budget/timeline, but worth having in the written recommendations since Matt's team will eventually want this addressed before a public launch.

---

## 10. Hosting is Railway-only; client's existing stack is Azure

**Current state:** Deployment target is Railway exclusively — two services (`document-copilot-backend`, `document-copilot-frontend`) per [`docs/guides/railway-deployment.md`](../../docs/guides/railway-deployment.md), Supabase hosted separately. No AWS/GCP/Azure infrastructure exists anywhere in the repo (the only Azure/AWS/GCP references found were unrelated sample 10-K content about those companies).

**What CORA.ai needs:** The discovery notes are explicit that ReWild already runs an Azure SQL backend and that the "clean sheet" pivot away from AnythingLLM was partly to enable "a seamless migration to a production Azure cloud compute space down the line" (discovery notes §5, "Clean Sheet Pivot" + "Technology Stack Recommendation"). Railway for the pilot itself is fine and matches SOW §3.1 ("developer-managed staging environment acceptable"), but since Docker is already the deployment unit, this is really a documentation/roadmap item: the SOW §10 recommendations document should spell out the Railway → Azure Container Apps/App Service migration path (container portability is already there; what's missing is Postgres/pgvector-on-Azure vs. Supabase, and secrets/config mapping to Azure Key Vault). No code change needed for the pilot; a paragraph is needed for the deliverable.

---

## Suggested prioritization for the pilot window

| # | Item | SOW-required? | Discovery-call commitment? | Relative effort |
|---|------|:---:|:---:|---|
| 1 | Generic document ingestion (PDF/DOCX) | Yes (§3.2) | — | Small–Medium |
| 2 | System-prompt anti-disclosure hardening | Yes (§4.1) | Yes (§"IP Exfiltration Illusion") | Small |
| 3 | Adversarial/IP-extraction test suite + report | Yes (§4.2, deliverable in §10) | — | Small–Medium |
| 4 | In-chat feedback + on/off-framework tagging | Yes, minimal version (§3.3) | Yes, structured version (§5) | Medium–Large |
| 5 | Cost/latency telemetry (persisted, P50/P95/P99) | Yes (§5) | Yes, refined metric (§2, mod §3–4) | Medium |
| 6 | AI disclosure + Terms of Use notice | Yes (§3.3, §4.1) | — | Small |
| 7 | Closed/named-tester access | Yes (§4.1, §9) | — | Small |
| 8 | Minimal SME review page | Implied (report deliverable, §10) | Yes (§"SME Feedback Loop") | Medium |
| 9 | Secrets manager | Explicitly deferred (§4.3) | — | Defer — recommendations doc only |
| 10 | Azure hosting migration path | Out of scope (§6, §3.1 allows staging) | Mentioned as future direction | Defer — recommendations doc only |

Items 1–8 are what makes the pilot deployable and contractually compliant; items 9–10 belong in the written recommendations/production-roadmap deliverable rather than the pilot build itself.
