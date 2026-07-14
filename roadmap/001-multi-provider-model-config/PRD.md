# Multi-Provider Model Configuration (GCP / AWS / OpenAI)

**ID:** 001
**Status:** Proposed
**Area:** Backend

## Summary

Replace the current single-vendor, OpenAI-only model configuration with a
provider-agnostic setup so the chat agent, embeddings, and grounding judge
can each be deployed against OpenAI, GCP Vertex AI, or AWS Bedrock via
deploy-time configuration, without code changes.

## Motivation / Problem

Every model call in the backend is hardwired to OpenAI, both in
configuration naming and in client construction:

- `Settings` (`backend/app/config.py`) only has `openai_*` fields
  (`openai_api_key`, `openai_chat_model`, `openai_embedding_model`,
  `openai_grounding_model`, etc.) — there is no concept of "provider" at
  all, just an OpenAI key and OpenAI model names.
- The chat agent (`backend/app/assistant/agent.py:8-33`) is closer to
  provider-agnostic already: it uses `pydantic_ai`'s
  `OpenAIChatModel` / `OpenAIProvider` from `pydantic_ai.models.openai` /
  `pydantic_ai.providers.openai`, but nothing else in the codebase does.
- Embeddings (`backend/app/retrieval/embeddings.py:5-21` for live query
  embedding, `backend/ingest/embeddings.py:5-27` for document ingest) and
  the grounding judge (`backend/app/grounding/validator.py:11-81`) all
  instantiate the raw `openai.OpenAI` SDK client directly and call
  `.embeddings.create()` / `.chat.completions.create()` (or equivalent)
  against OpenAI's API.

This is driven by multiple concerns at once: avoiding vendor lock-in,
enabling cost optimization by routing to different providers/models,
meeting potential enterprise/compliance requirements to run inference
inside a customer's own GCP or AWS environment, and reducing exposure to
an OpenAI-specific outage or rate limit as a single point of failure.
Today none of that is possible without rewriting client construction
code in four separate files.

## Current State

- `backend/app/config.py` — `Settings` class holds only `openai_*`
  fields; no `model_provider` concept exists.
- `backend/app/assistant/agent.py:8-9,31-33,48-54` — builds
  `OpenAIChatModel(settings.openai_chat_model, provider=OpenAIProvider(api_key=settings.openai_api_key))`
  for the pydantic_ai agent.
- `backend/app/retrieval/embeddings.py:1-21` — raw `openai.OpenAI` client,
  used for live query embedding at retrieval time.
- `backend/ingest/embeddings.py:1-27` — raw `openai.OpenAI` client, used
  for document ingest embedding generation.
- `backend/app/grounding/validator.py:11,66-81` — `OpenAIGroundingJudge`
  wraps a raw `openai.OpenAI` client for the grounding/fact-check judge
  model.
- `backend/pyproject.toml:13,17` — dependencies are pinned to
  `openai==2.38.0` and `pydantic-ai==1.104.0`. `pydantic-ai` already
  ships provider modules for Bedrock and Vertex/Google
  (`pydantic_ai.providers.bedrock`, `pydantic_ai.providers.google`) that
  are not currently installed as extras or used anywhere.
- `backend/.env.example` — documents only `OPENAI_API_KEY` and related
  OpenAI settings, no provider selection.

## Proposed Solution

1. Introduce a single `model_provider` setting (`openai` | `vertex` |
   `bedrock`) in `Settings`, read once at startup, deploy-time only (no
   runtime/per-request switching).
2. Replace the `openai_*`-prefixed settings with provider-neutral names
   (`chat_model`, `embedding_model`, `grounding_model`,
   `embedding_dimensions`, etc.) plus a provider-specific credentials
   block (e.g. `openai_api_key`, `gcp_project`/`gcp_location` for Vertex,
   `aws_region`/AWS credential chain for Bedrock), so switching provider
   doesn't rename every model field.
3. For the chat agent, extend the existing `pydantic_ai` pattern in
   `agent.py`: build the `Model`/`Provider` pair via a small factory
   keyed on `settings.model_provider`, using `pydantic_ai`'s built-in
   `BedrockProvider` and `GoogleProvider`/Vertex support instead of
   hardcoding `OpenAIChatModel`/`OpenAIProvider`.
4. For embeddings (`retrieval/embeddings.py`, `ingest/embeddings.py`) and
   the grounding judge (`grounding/validator.py`), introduce a thin
   internal embedding/judge client interface with one implementation per
   provider (OpenAI SDK, GCP Vertex AI SDK, AWS Bedrock runtime SDK),
   selected by the same `model_provider` setting, so call sites depend on
   the interface rather than the OpenAI SDK directly.
5. Update `pyproject.toml` to add the Bedrock/Vertex extras or SDKs
   needed, and update `.env.example` to document the new provider
   selection and per-provider credential variables.

## Scope / Non-Goals

- No runtime or per-request provider switching — provider is fixed at
  deploy time via configuration/redeploy, per user decision.
- No re-embedding or backfill of the existing document store if the
  embedding provider is changed. Embedding dimension/model
  compatibility across providers, and any migration of previously
  embedded documents, is explicitly out of scope for this ticket and
  would need a follow-up.
- No automatic failover between providers (e.g. falling back to Bedrock
  if OpenAI errors) — this ticket only makes the provider swappable, not
  dynamically resilient.
- No UI/admin surface for provider selection — configuration only.
- No cost-based routing logic (e.g. picking cheapest provider per
  request) — this ticket enables the plumbing that a future
  cost-routing ticket could build on.

## Acceptance Criteria

- [ ] `Settings` exposes a `model_provider` field (`openai` | `vertex` |
      `bedrock`) with `openai` as the default, and provider-neutral model
      name fields replacing the `openai_*`-prefixed ones.
- [ ] The chat agent (`agent.py`) constructs its `pydantic_ai` model via a
      provider factory driven by `settings.model_provider`, supporting all
      three providers.
- [ ] Query embedding (`retrieval/embeddings.py`) and ingest embedding
      (`ingest/embeddings.py`) both go through a shared embedding client
      interface with OpenAI, Vertex, and Bedrock implementations, selected
      via `settings.model_provider`.
- [ ] The grounding judge (`grounding/validator.py`) is refactored to use
      the same provider-selection pattern rather than a hardcoded
      `OpenAIGroundingJudge`.
- [ ] Setting `model_provider=vertex` or `model_provider=bedrock` with
      valid credentials routes chat, embeddings, and grounding calls to
      that provider with no other code changes.
- [ ] `.env.example` documents all three providers' required
      configuration.
- [ ] Existing behavior with `model_provider=openai` (the default) is
      unchanged — no regression for current deployments.

## Testing Plan

- Unit tests for the provider factory/interface selection logic (given a
  `model_provider` value, the correct provider class is constructed) for
  chat, embeddings, and grounding.
- Existing agent/retrieval/grounding tests continue to pass unmodified
  with `model_provider=openai` (default), proving no behavior change for
  current users.
- Manual smoke test against a real Vertex AI project and a real Bedrock
  model (using `backend/scripts/smoke_assistant.py` or equivalent) to
  confirm end-to-end chat + embedding + grounding calls succeed against
  at least one non-OpenAI provider before marking this Done.

## Open Questions

- Which specific GCP Vertex and AWS Bedrock models should be the
  supported defaults for chat/embedding/grounding (exact model IDs), and
  does the team already have GCP/AWS accounts provisioned to test
  against?
