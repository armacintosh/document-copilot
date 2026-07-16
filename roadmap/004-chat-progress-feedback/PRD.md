# Chat Progress & Feedback UX During Response Generation

**ID:** 004
**Status:** Proposed
**Area:** Frontend

## Summary

Give users clearer, more granular real-time feedback while a chat response is
being generated — especially during the parts of the pipeline that are
currently invisible or silent (tool-use loop, grounding verification,
verification retries). This is a perception/UX fix, not a latency fix: it
does not reduce time-to-first-token, it makes the wait legible.

## Motivation / Problem

The v0 pilot's response pipeline does a lot of work before any answer text
reaches the user: an agentic tool-use loop (up to 20 LLM round-trips) to
search and read filings, followed by a separate grounding-validation LLM
call that can silently re-run the entire agent up to twice more if
citations don't check out. During all of this, the user only sees a single
shimmering status line. When a grounding retry fires, the wait effectively
doubles with no visible explanation, which reads as the app being stuck.

## Current State

- `frontend/src/components/chat/PipelineStatus.tsx` renders one animated
  shimmer-gradient text line (e.g. "Analyzing your question…", "Researching
  filings…"), `aria-live="polite"`.
- Status updates are pushed from the backend as SSE `StatusPart`s emitted at
  a handful of points: `backend/app/chat/orchestrator.py:62,95,103,115`
  (analyzing, tool-start, verifying, retrying, streaming), sourced from
  `backend/app/assistant/status.py` / `backend/app/assistant/progress.py`.
- `frontend/src/hooks/useChatTransport.ts:8-45` tees the SSE stream and
  parses `status` parts separately from the AI-SDK message stream.
- The grounding-validation retry loop
  (`backend/app/grounding/validator.py:66-98`,
  `backend/app/chat/orchestrator.py:25,67-107`, `MAX_VALIDATION_ATTEMPTS=2`)
  can re-run the whole agent, but the current status vocabulary doesn't
  clearly surface "we're double-checking this answer" to the user as a
  distinct, reassuring state.
- What reaches the client as "streamed" text is not incremental generation:
  `backend/app/chat/streaming.py:33-43` takes the fully-generated
  `answer.answer` string and re-chunks it word-by-word after the agent run
  and grounding validation have both completed
  (`backend/app/chat/orchestrator.py:99`, `backend/app/chat/streaming.py:52-70`).

## Proposed Solution

Expand the status-event vocabulary and frontend presentation so the user
sees distinct, informative steps for each real pipeline stage, including
ones that are currently silent or generic:

- Distinguish "searching filings" vs "reading document X" vs "verifying
  answer" vs "double-checking citations, one moment" (retry) as separate,
  named states rather than folding them into one shimmer line.
- Surface a visible cue when a grounding retry is triggered
  (`orchestrator.py`'s retry path), instead of restarting the "analyzing"
  message with no acknowledgement that this is a second pass.
- Consider elapsed-time or step-count feedback (e.g. "step 3 of up to 20")
  so a long tool-use loop doesn't read as stalled, without overwhelming the
  UI with internal implementation detail.
- Keep implementation additive on top of the existing SSE `StatusPart`
  mechanism — no new transport is needed, this is about emitting more
  (and more specific) status events and rendering them more richly than a
  single shimmer line.

## Scope / Non-Goals

- Does not change actual response latency or the number of LLM calls made
  — that's [[005]] (Fast Response Mode) and [[006]] (Retrieval Latency
  Optimization).
- Does not implement true token-level streaming from the model — the
  answer is still assembled before display; this ticket only improves what
  the user sees *before* that text appears.
- Does not add a fast/slow mode toggle — that's ticket 005.

## Acceptance Criteria

- [ ] Each real backend pipeline stage (search, read document, verify,
      retry-verify) emits a distinct status event with distinguishable
      user-facing copy.
- [ ] When a grounding-validation retry occurs, the UI visibly communicates
      that a re-check is happening rather than silently repeating the
      initial "analyzing" state.
- [ ] Status UI is tested/reviewed for a request that takes >10s and one
      that triggers at least one grounding retry, confirming the user has
      continuous, non-repetitive feedback throughout.
- [ ] No regression to existing `aria-live` accessibility behavior.

## Testing Plan

Manual verification against the running pilot: trigger a normal chat
response, a long multi-tool-call response, and (if reproducible in a test
environment) a grounding-retry response, and confirm the status line
reflects each distinct stage. Add/update frontend component tests for
`PipelineStatus.tsx` covering the new status states.

## Open Questions

None.
