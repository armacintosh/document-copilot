# Migrate to AWS Bedrock (Claude) for Chat, Grounding, and FTS Keywords

**ID:** 003
**Status:** Proposed
**Area:** Backend

## Summary

Stop depending on the OpenAI API key for the chat agent, the grounding
judge, and FTS keyword extraction, and run all three against AWS Bedrock
using Claude models instead — with a different Bedrock model selectable
per function via deploy-time config. This is a self-contained migration
that does not wait on the broader multi-provider abstraction proposed in
[001](../001-multi-provider-model-config/PRD.md); if 001 is ever built,
this ticket's Bedrock client code should be folded into its provider
factory. AWS Bedrock has not been set up at all yet for this project, so
this ticket also covers the one-time AWS-side setup.

## Motivation / Problem

Every LLM call in the backend other than embeddings is hardwired to the
OpenAI API using `settings.openai_api_key`:

- Chat agent (`backend/app/assistant/agent.py:8-9,31-34`) builds a
  `pydantic_ai` `OpenAIChatModel`/`OpenAIProvider` directly from
  `settings.openai_chat_model` / `settings.openai_api_key`.
- Grounding judge (`backend/app/grounding/validator.py:11,66-68,80-94`)
  instantiates a raw `openai.OpenAI` client and calls
  `chat.completions.parse(model=settings.openai_grounding_model, ...)`.
- FTS keyword extraction (`backend/app/retrieval/keywords.py:7,111-112,254-263`)
  also instantiates a raw `openai.OpenAI` client and calls
  `chat.completions.parse(model=settings.retrieval_fts_keyword_model, ...)`.

The goal is to stop using the previously-configured OpenAI API key
entirely for these three call sites and run them on AWS Bedrock instead,
picking whichever Claude (or other Bedrock-hosted) model fits each
function best. AWS Bedrock is not provisioned for this project yet —
no AWS account access, no model access requests, no IAM credentials —
so getting a working end-to-end call against Bedrock is itself part of
the work, not just a code change.

Query and ingest embeddings (`backend/app/retrieval/embeddings.py`,
`backend/ingest/embeddings.py`) stay on OpenAI for now — see Scope /
Non-Goals.

## Current State

- `backend/app/config.py:21-27` — `Settings` has `openai_api_key`,
  `openai_chat_model` (default `gpt-5.5`), `openai_grounding_model`
  (default `gpt-4.1-mini`), and (separately) `retrieval_fts_keyword_model`
  (default `gpt-4.1-mini`, `config.py:34`). No AWS/Bedrock fields exist.
- `backend/app/assistant/agent.py:8-9,31-34` — chat agent model
  construction, OpenAI-only.
- `backend/app/grounding/validator.py:11,66-68,80-94` —
  `OpenAIGroundingJudge` wraps a raw `openai.OpenAI` client.
- `backend/app/retrieval/keywords.py:7,111-112,254-263` — raw
  `openai.OpenAI` client used for keyword extraction, with a
  deterministic non-LLM fallback (`_deterministic_fallback`) already in
  place if the call fails or returns too few terms.
- `backend/pyproject.toml:13,17` — `openai==2.38.0`, `pydantic-ai==1.104.0`.
  `pydantic-ai` ships `pydantic_ai.providers.bedrock` /
  `pydantic_ai.models.bedrock`-style support, not currently installed as
  an extra or used.
- `backend/.env.example:18-26` — documents only `OPENAI_API_KEY` and
  OpenAI model settings; no AWS credential or region variables exist
  anywhere in the repo.
- Frontend (`frontend/src/components/chat/MessageList.tsx:42`) has no
  model name, provider name, or API key anywhere in client code or UI —
  the only "model" reference is a code comment. There is no frontend
  work required by this ticket.
- Embeddings (`backend/app/retrieval/embeddings.py`,
  `backend/ingest/embeddings.py`) and the pgvector column dimension
  (tied to `openai_embedding_dimensions`, per the comment in
  `backend/app/database/models/constants.py:1`) are unaffected by this
  ticket — see Scope / Non-Goals.
- AWS side: no AWS account, IAM user, Bedrock model access requests, or
  credentials currently exist for this project.

## Proposed Solution

1. **AWS setup (manual, one-time, documented in this ticket's
   Acceptance Criteria, not automated):**
   - Create/identify an AWS account and IAM user (or role) scoped to
     Bedrock `InvokeModel`/`InvokeModelWithResponseStream` permissions
     in `us-west-2` — chosen to match Supabase (confirmed on AWS
     `us-west-2` via the pooler connection string) and Railway's `sfo`
     deployment region, minimizing the Railway↔Bedrock and
     Railway↔Supabase network hops.
   - Request model access for the chosen Claude model(s) in the AWS
     Bedrock console (Bedrock requires an explicit model-access grant
     per account/region before a model ID can be invoked).
   - Generate an access key pair for the IAM user (per the "env var
     access keys" decision below).
2. **Config:** add `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
   `AWS_REGION` and three model-selection fields to `Settings` —
   `bedrock_chat_model`, `bedrock_grounding_model`,
   `bedrock_fts_keyword_model` — each independently configurable so a
   cheaper/faster Claude model can be used for grounding/keyword
   extraction than for the main chat agent. Remove `openai_chat_model`,
   `openai_grounding_model`, and `retrieval_fts_keyword_model` (or leave
   them unused/removed — no dual-provider fallback is needed per Scope).
3. **Chat agent:** replace `OpenAIChatModel`/`OpenAIProvider` in
   `agent.py` with `pydantic_ai`'s Bedrock model/provider, constructed
   from `settings.bedrock_chat_model` and the AWS credentials/region in
   `Settings` (or the default boto3 credential chain populated from
   those env vars).
4. **Grounding judge:** replace `OpenAIGroundingJudge`'s raw
   `openai.OpenAI` client with a Bedrock-backed implementation of the
   same `GroundingJudge` protocol, using `boto3`'s `bedrock-runtime`
   client (`invoke_model` with Claude's Messages API request/response
   shape) and `settings.bedrock_grounding_model`, preserving the
   existing structured-output contract (`CitationGroundingDecisionList`).
5. **FTS keyword extraction:** replace the raw `openai.OpenAI` client in
   `keywords.py` with the same Bedrock-backed pattern, using
   `settings.bedrock_fts_keyword_model`. Keep the existing
   `_deterministic_fallback` behavior unchanged (it already fires on any
   exception, so a Bedrock outage degrades the same way an OpenAI outage
   does today).
6. Update `backend/pyproject.toml` to add `boto3`/`pydantic-ai`'s
   Bedrock extra as needed, and rewrite `backend/.env.example` to
   document the AWS variables and the three Bedrock model fields in
   place of the removed OpenAI ones.
7. Remove `openai_api_key` and the now-unused OpenAI client
   construction from these three call sites. `openai` remains a
   dependency only because `embeddings.py`/`ingest/embeddings.py` still
   use it (see Scope / Non-Goals).

## Scope / Non-Goals

- **Embeddings stay on OpenAI.** Query embedding
  (`retrieval/embeddings.py`) and ingest embedding
  (`ingest/embeddings.py`) are explicitly out of scope. Bedrock's
  embedding models (e.g. Titan Embed) do not produce OpenAI-compatible
  1536-dimension vectors, and the existing pgvector column/index and
  already-ingested documents are pinned to that dimension. Moving
  embeddings to Bedrock requires a re-embedding/backfill migration and
  is deliberately deferred to a separate follow-up ticket. As a direct
  consequence, `OPENAI_API_KEY` cannot be fully removed from
  `.env`/deployment config by this ticket alone — it will still be
  required for embeddings until that follow-up lands.
- **No dependency on ticket 001.** This ticket does not wait for or
  require the general multi-provider factory/abstraction proposed in
  001. It ships its own direct Bedrock client code. If 001 is
  implemented later, folding this ticket's Bedrock provider logic into
  001's factory pattern is a follow-up, not part of this ticket.
- **No runtime/user-facing model switching.** Per-function model choice
  (`bedrock_chat_model`, `bedrock_grounding_model`,
  `bedrock_fts_keyword_model`) is deploy-time configuration only, same
  pattern as today's OpenAI model settings. No admin UI, no frontend
  changes, no end-user-visible model picker.
- **No automated AWS provisioning.** Creating the AWS account, IAM
  user/role, and requesting Bedrock model access is manual, one-time
  setup performed by the user and documented here — not scripted or
  automated as part of this ticket.
- **No multi-region or failover logic.** A single AWS region
  (`us-west-2`) is configured; no cross-region fallback.

## Acceptance Criteria

- [ ] AWS account has an IAM user/role with Bedrock invoke permissions
      in `us-west-2`, and model access has been granted for the chosen
      Claude model(s) in the Bedrock console for that region.
- [ ] `Settings` exposes `aws_access_key_id`, `aws_secret_access_key`,
      `aws_region`, `bedrock_chat_model`, `bedrock_grounding_model`, and
      `bedrock_fts_keyword_model`; the old `openai_chat_model`,
      `openai_grounding_model`, and `retrieval_fts_keyword_model` fields
      are removed.
- [ ] Chat agent (`agent.py`) runs against Bedrock via
      `settings.bedrock_chat_model`, with no `OpenAIChatModel`/
      `OpenAIProvider` reference remaining in that file.
- [ ] Grounding judge (`validator.py`) runs against Bedrock via
      `settings.bedrock_grounding_model`, implementing the existing
      `GroundingJudge` protocol with no behavior change to
      `GroundingValidator.validate`'s pass/fail contract.
- [ ] FTS keyword extraction (`keywords.py`) runs against Bedrock via
      `settings.bedrock_fts_keyword_model`, with the existing
      `_deterministic_fallback` behavior unchanged.
- [ ] `openai_api_key` / `OpenAI` client construction is removed from
      `agent.py`, `validator.py`, and `keywords.py`. `openai_api_key`
      remains in `Settings` only because `embeddings.py`/
      `ingest/embeddings.py` still require it.
- [ ] `.env.example` documents the AWS credential variables and the
      three Bedrock model fields; OpenAI chat/grounding/keyword model
      variables are removed from it (the embedding-related OpenAI
      variables remain).
- [ ] A real end-to-end chat query, a real grounding validation, and a
      real FTS keyword extraction call each succeed against actual
      Bedrock model access (not mocked) before this ticket is marked
      Done.

## Testing Plan

- Unit tests for the Bedrock-backed `GroundingJudge` implementation and
  the Bedrock-backed keyword extraction call, mocking the
  `bedrock-runtime` client, mirroring the existing OpenAI-backed test
  coverage for these modules.
- Existing grounding validator and keyword extraction tests are updated
  to exercise the Bedrock code path (or parameterized across providers
  if a fake/test double is introduced) rather than deleted.
- Manual smoke test: run the existing chat flow
  (`backend/scripts/smoke_assistant.py` or equivalent) end-to-end
  against real Bedrock model access, confirming the chat agent,
  grounding judge, and FTS keyword extraction all return real Bedrock
  responses. This is required before Done, since Bedrock model access
  grants and IAM permissions can't be fully verified by mocks.

## Open Questions

- Exact Bedrock model IDs for `bedrock_chat_model` and
  `bedrock_grounding_model`/`bedrock_fts_keyword_model` — to be
  confirmed at implementation time against whatever Claude models are
  currently available on Bedrock in `us-west-2` (model access has not
  yet been requested in the Bedrock console).
