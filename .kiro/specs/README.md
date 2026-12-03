# Specifications Directory

This directory (`.kiro/specs/`) holds Kiro-authored specification artifacts (`requirements.md`, `design.md`, and `tasks.md`). Each entry under `## Status` records whether it executed in Kiro Spec mode (`tasks.meta.json`) or in a Kiro IDE agent session (with `v0.8.0` Spec 2 work implemented in T3 Code per [`docs/TOOL_ATTRIBUTION.md`](../../docs/TOOL_ATTRIBUTION.md)).

Specification execution history and task checklists are never fabricated or pre-populated here.

For repository-level architecture, formal core specifications (`docs/specs/01-gts-verification-core/`), and tooling disclosure, see:
- [`docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md)
- [`docs/TOOL_ATTRIBUTION.md`](../../docs/TOOL_ATTRIBUTION.md)
- [`docs/specs/01-gts-verification-core/requirements.md`](../../docs/specs/01-gts-verification-core/requirements.md)
- [`docs/specs/01-gts-verification-core/design.md`](../../docs/specs/01-gts-verification-core/design.md)
- [`docs/specs/01-gts-verification-core/tasks.md`](../../docs/specs/01-gts-verification-core/tasks.md)

## Status
- `release-artifact-preflight/`: all tasks are complete. The `tasks.meta.json` file is written by Kiro Spec mode. It was committed once, in `29b56c5`, and has not changed in git since. Its entries are:
  - All five leaf tasks (1, 2.1, 2.2, 3, and 4) have an entry for execution `03479637` between 2026-11-26T06:59:30.214Z and 06:59:30.221Z. They fall within 7 ms of each other, which fits Kiro queuing all five tasks at once. They are treated here as queue entries, not as evidence that a task ran.
  - Tasks 1, 2.1, and 2.2 also have later entries for execution `03479637`: Task 1 at 06:59:37Z and 07:02:57Z, Task 2.1 at 07:03:03Z and 07:05:53Z, and Task 2.2 at 07:06:00Z. These later entries are the Spec-mode task activity that Kiro recorded.
  - Task 2.2 has one more entry from a second Spec-mode execution, `bfcf3f75`, in a resumed chat session at 07:16:22Z.
  - Tasks 3 and 4 have only the queued entry. They were completed and verified afterwards in a Kiro IDE 1.5.49 session against the `v0.7.0` CI baseline (run `45972124919`).

  The verification record is at the end of [`tasks.md`](./release-artifact-preflight/tasks.md).
- `skeleton-crew-hub-and-starter/` (v0.8.0 Spec 1): tasks 1 to 8 are complete and were verified in a Kiro IDE agent session, not by Spec-mode task execution. Task 2.1 was closed on 2026-12-03 in a new Kiro IDE 1.5.49 session. That session's log records `ContextualHookInvoked` entries for `verify-boundaries.json` on agent saves under `packages/*/src`. A process listing showed `pnpm verify:boundaries` running under the Kiro extension host, and the boundary test recorded a pass. No hook output was returned to the agent. See the records at the end of [`tasks.md`](./skeleton-crew-hub-and-starter/tasks.md).
