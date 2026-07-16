# Fast Response Mode (User-Facing Quick Response Toggle)

**ID:** 005
**Status:** Proposed
**Area:** Backend

## Summary

Add a user-facing toggle that lets a user request a quicker, lighter-weight
response in exchange for reduced thoroughness, as an alternative to the
default full pipeline (agentic tool loop + grounding validation with
retries). Reducing time-to-first-token for users who want a fast answer
rather than the pilot's default deep-verification behavior.

## Motivation / Problem

Every chat turn today runs the same expensive pipeline regardless of query
complexity: an agentic loop that can make up to 20 LLM round-trips
(`backend/app/config.py:26`, `openai_agent_request_limit`), followed by a
separate grounding-validation LLM call that can re-run the entire agent up
to twice more on failure (`backend/app/chat/orchestrator.py:25,67-107`,
`MAX_VALIDATION_ATTEMPTS=2`). There's currently no way for a user (or the
system) to say "give me a fast, good-enough answer" instead of always
paying for the full verification pipeline — even for simple queries that
don't need it.

## Current State

- `backend/app/assistant/agent.py:31-41` builds a single `pydantic_ai.Agent`
  with a fixed model (`settings.openai_chat_model`, default `gpt-5.5`,
  `config.py:24`) and no notion of a "mode."
- `openai_agent_temperature` (`config.py:27`) is defined but not actually
  passed into the model/agent construction — currently dead config.
- The tool-use loop (`backend/app/assistant/tools.py:147-259`,
  `search_filings` / `read_chunk(s)` / `read_surrounding_chunks`) always
  runs to whatever depth the agent decides, bounded only by the 20-call
  limit.
- Grounding validation (`backend/app/grounding/validator.py:66-98`, using
  `gpt-4.1-mini` per `config.py`'s grounding model setting) always runs
  after the agent finishes and can trigger a full agent re-run on failure.
- No config, flag, or UI element for a "fast" vs "thorough" mode exists
  anywhere in the codebase today.
- Related but distinct: `roadmap/001-multi-provider-model-config` and
  `roadmap/003-bedrock-claude-migration` are about swapping/adding LLM
  providers, not about a per-request speed/quality trade-off.

## Proposed Solution

Add a user-facing toggle (e.g. "Fast" vs "Thorough") that changes how the
existing pipeline runs for that request. The exact mechanism is an open
question to be resolved by investigation as the first step of this ticket
— candidates include (not mutually exclusive):

- Reducing the tool-call budget (`openai_agent_request_limit`) for fast
  mode so the agent commits to an answer sooner.
- Skipping or relaxing grounding-validation retries in fast mode (accept
  the first pass rather than re-running on validation failure).
- Routing fast mode to a smaller/cheaper model, if/once multi-provider
  config from ticket 001/003 lands.
- Any combination of the above, chosen based on measured latency
  contribution of each stage (tool loop vs. grounding validation vs.
  model choice).

Because the right trade-off isn't yet known, this ticket should start with
a short measurement pass (instrument or log per-stage latency: agent loop
duration, grounding validation duration, retry count) before committing to
the fast-mode mechanism.

## Scope / Non-Goals

- Does not change retrieval internals (chunking, fusion, candidate counts)
  — that's [[006]] (Retrieval Latency Optimization).
- Does not change the loading/status UI — that's [[004]] (Chat Progress &
  Feedback UX), though the toggle control itself is a small UI addition.
- Does not require the multi-provider work in tickets 001/003 to be done
  first; if it later becomes available, fast mode can adopt a lighter
  model as one of its levers, but that's not a blocking dependency.
- Does not aim to make "Thorough" mode faster — this ticket is additive,
  not a rewrite of the default pipeline.

## Acceptance Criteria

- [ ] Per-stage latency (tool loop, grounding validation, retries) is
      measured for representative queries to inform which lever(s) fast
      mode should pull.
- [ ] A user-facing toggle exists to select fast vs. default (thorough)
      response mode.
- [ ] Fast mode demonstrates a measurable reduction in time-to-first-token
      (or time-to-final-answer, if true token streaming isn't in place yet)
      versus the default pipeline, on a representative query set.
- [ ] Fast mode's answer quality/groundedness is evaluated against an
      agreed acceptable bar — not assumed acceptable by default.
- [ ] Toggle state is clearly communicated back to the user (e.g. reflected
      in the response or status UI) so it's clear which mode produced an
      answer.

## Testing Plan

Benchmark a fixed set of representative queries (mix of simple lookups and
multi-document synthesis questions) in both modes, measuring wall-clock
latency and comparing grounding/quality outcomes. Manual QA of the toggle
in the chat UI. Add backend tests covering the reduced tool-call-limit /
skip-retry code paths introduced.

## Open Questions

- Which lever(s) (tool-call budget, grounding-retry skipping, model choice)
  should fast mode actually pull, and in what combination? To be answered
  by the measurement pass described above before implementation.
- What latency target justifies calling a response "fast" (e.g. target
  TTFT or total-response-time threshold)?
- What's the acceptable quality/groundedness floor for fast-mode answers,
  and who signs off on it?
