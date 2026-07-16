# Retrieval Pipeline Latency Optimization

**ID:** 006
**Status:** Proposed
**Area:** Backend

## Summary

Investigate and reduce the latency contribution of the retrieval pipeline
(embedding, keyword extraction, semantic + full-text search, fusion, chunk
hydration) to overall chat response time. This is the larger, more
open-ended of the latency tickets — likely to produce sub-tasks once the
research phase completes.

## Motivation / Problem

Retrieval isn't a single up-front step — it happens *inside* the agent's
tool-use loop, meaning the whole retrieval pipeline can run multiple times
per chat turn (once per `search_filings` tool call, up to the agent's
20-call budget). Each invocation itself does non-trivial work: an LLM call
to extract FTS keywords, an embedding call, two concurrent searches, rank
fusion, and DB hydration with neighbor-chunk expansion. None of this has
been profiled, so it's unclear how much of total response latency is
retrieval versus the agent's reasoning/tool-selection overhead versus
grounding validation (see [[005]]).

## Current State

- `backend/app/retrieval/retriever.py:22-165` — main retrieval entry point.
  Runs `embed_query` and `extract_fts_keywords` concurrently via a
  `ThreadPoolExecutor(max_workers=2)` (`retriever.py:67-71`);
  `extract_fts_keywords` is itself an LLM call
  (`retrieval_fts_keyword_model`, default `gpt-4.1-mini`,
  `backend/app/config.py:34`). Semantic search and full-text search then run
  concurrently (`retriever.py:134-164`), merged via reciprocal rank fusion
  (`backend/app/retrieval/fusion.py`, invoked at `retriever.py:82-85`), then
  top chunks are hydrated from the DB with neighbor-chunk expansion
  (`retriever.py:94-129`).
- Invoked from the agent's `search_filings` tool
  (`backend/app/assistant/tools.py:57-70`), which the agent can call
  repeatedly within a single turn.
- Tuning knobs already exist in config (`retrieval_candidate_k`,
  `retrieval_top_k`, `retrieval_rrf_k`, per `config.py`) but have not been
  evaluated for latency impact, only (presumably) for retrieval quality.
- No caching layer for repeated keyword-extraction or embedding calls
  within or across turns.

## Proposed Solution

Two-phase approach:

1. **Measure**: instrument `retriever.py` to log per-stage latency
   (keyword-extraction LLM call, embedding call, semantic search,
   full-text search, fusion, hydration) and how many times
   `search_filings` is invoked per turn across representative queries.
   This produces the data needed to prioritize phase 2.
2. **Optimize**, guided by phase 1 findings — candidate directions to
   evaluate (not commit to blindly):
   - Whether `extract_fts_keywords` needs to be an LLM call at all versus a
     cheaper deterministic/keyword-extraction approach, since it currently
     adds a full model round-trip before search even starts.
   - Whether the agent's ability to call `search_filings` repeatedly is
     necessary, or whether a single well-formed retrieval per turn (with a
     larger initial candidate set) could replace multiple narrower
     searches — reducing repeated pipeline cost.
   - Caching embeddings/keyword-extraction results for identical or
     near-identical queries within a session.
   - Tuning `retrieval_candidate_k` / `retrieval_top_k` for a better
     latency/quality trade-off.

## Scope / Non-Goals

- Does not change the agent's tool-use loop structure or budget itself,
  or the grounding-validation retry behavior — those are covered by
  [[005]] (Fast Response Mode), though findings here may inform that
  ticket's choice of levers.
- Does not change the frontend status/progress UI — that's [[004]].
- Does not require switching LLM providers (tickets 001/003) — any model
  swap for the keyword-extraction step is a candidate optimization to be
  proposed here, not a hard dependency on those tickets landing first.
- Does not commit to a specific optimization up front — phase 1
  measurement determines which phase 2 changes (if any) are worth doing,
  and this ticket may spawn follow-up tickets once that data exists.

## Acceptance Criteria

- [ ] Per-stage retrieval latency is measured and reported for a
      representative set of queries, including how many times
      `search_filings` fires per turn.
- [ ] At least one concrete optimization is identified with expected
      latency impact, based on the measurement data.
- [ ] Any optimization implemented is verified not to regress retrieval
      recall/precision (existing retrieval quality checks, or new ones if
      none exist).
- [ ] Findings and recommendations are documented, even for optimizations
      not implemented in this ticket, so they can seed follow-up tickets.

## Testing Plan

Add lightweight timing instrumentation to `retriever.py` (or use existing
logging/observability if present) and run it against a representative
query set to gather baseline numbers. For any implemented optimization,
compare before/after latency on the same query set, and run existing (or
new) retrieval-quality evaluation to confirm no quality regression.

## Open Questions

- Is there an existing retrieval-quality evaluation set/harness to guard
  against regressions, or does one need to be created as part of this
  ticket?
- What's the acceptable latency budget for retrieval specifically, given
  it may run multiple times per turn?
