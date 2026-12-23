# 0002. Book content is generated offline, not live

- Status: Accepted (15 Dec 2026, written up 22 Dec 2026)

## Context

Turning a book into graded, mixed-language versions needs an AI model plus checks and a human review. Doing that while someone reads would be slow, costly, unpredictable and impossible to review.

## Decision

- Content is built **ahead of time by a batch pipeline** (Node/TypeScript, an LLM with structured output, dictionary checks against LOD, automatic evaluations), then reviewed by a native speaker.
- The app only reads finished, reviewed JSON files. It never calls an AI model while you read.
- The pipeline comes after the reader (phase B). Until then, a hand-built sample chapter is used.

## Consequences

- Every sentence a reader sees can be checked before it ships by a native speaker.
- AI costs are one-off per book, not per reader.
- Fixing content means re-running the pipeline; stable ids keep learner progress intact.

## Rejected alternatives

Generating text live on the device or server (no review possible, cost grows with readers, slow).
