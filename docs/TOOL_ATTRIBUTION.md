# Development & Tooling Disclosure

RuleCanvasKit is authored and maintained by Ramchandra Karki using AI-assisted software engineering tools for specification review, code implementation, testing, and verification, alongside Kiro workspace configuration files tracked under `.kiro/`.

## Engineering & Verification Practices

- **Maintainer ownership**: All architectural decisions, formal engine contracts, boundary rules, and merge approvals are owned and verified by the repository maintainer.
- **Reproducible verification**: Every change is validated deterministically via strict ES2022 TypeScript compilation, unit and regression tests, seeded property-based differential tests, package-boundary checks, and benchmarks (`pnpm test`, `pnpm verify:boundaries`, `pnpm verify:hygiene`, `pnpm bench`).
- **Kiro workspace configuration**: `.kiro/steering/`, `.kiro/agents/`, and `.kiro/hooks/` store versioned workspace rules (`architecture-boundaries.md`, `engine-correctness.md`, `workbench-ui-and-reports.md`), a read-only `boundary-auditor` agent definition, and `PostFileSave` hook definitions (`verify-core.json`, `verify-boundaries.json`). The hooks run on agent file saves in Kiro IDE (see the Task 2.1 record below). The same build, boundary, and test commands are also run directly with `pnpm`, both locally and in GitHub Actions CI.
- **Kiro review**: A Kiro `semantic_reviewer` agent session (`sess_bf012308`, 2026-11-25 21:16–21:28 UTC) reviewed the shared workbench integration against the package boundaries and verification contracts. The session was launched from T3 Code. It covered the range `087de11...933d77d`, an intermediate head of PR #17. It read the code statically and did not run tests, so it reports no execution results. Its verdict was `NEEDS_CHANGES`. It confirmed three findings:
  - The legacy `createBrowserVerifyWorker` sent `generation: 0`, which the shipped worker rejects, so requests would never get a reply.
  - `createVerifyClient` accepted results after a structural check only.
  - History session IDs restarted on every page load.

  Two later commits address these findings. `b125764` fixes the legacy worker replies and rejects inconsistent verdict metadata, with regression tests. `8e8c80c` hardens the history session stamps. The session log is kept in the maintainer's local Kiro session store and is not tracked in this repository.
- **Kiro CLI steering**: In a clean workspace containing the tracked Kiro configuration, Kiro CLI loaded the architecture steering and used it to explain why the verifier stays domain-neutral, deterministic, and separate from the browser workbenches.
- **Kiro Spec execution**: `.kiro/specs/release-artifact-preflight/` holds the requirements-first specification, design, and task plan for the local release artifact preflight, created in Kiro Spec mode. It covers `scripts/release-preflight.mjs`, `scripts/release-preflight-archive.py`, `scripts/release-preflight-browser.mjs`, and `tests/release-preflight.test.mjs`. Its `tasks.meta.json` file has two kinds of entries:
  - All five leaf tasks have a queue entry from the same millisecond-scale batch.
  - Tasks 1, 2.1, and 2.2 also have later Spec-mode execution entries. Task 2.2 has an extra entry from a resumed second execution.

  Tasks 3 and 4 have only the queue entry. They were completed and verified in a Kiro IDE 1.5.49 session. The entry-by-entry breakdown is in [`.kiro/specs/README.md`](../.kiro/specs/README.md).
- **Kiro IDE agent session & boundary audit**: `.kiro/specs/skeleton-crew-hub-and-starter/` (`v0.8.0` Spec 1: static hub `site/`, `WorkbenchBrandLink`, and `templates/workbench-starter/`) was written and executed in a Kiro IDE 1.5.49 agent session rather than Spec-mode task execution (so no `tasks.meta.json` was generated). The read-only `boundary-auditor` agent audited the Spec 1 outputs across the five boundary areas. Task 2.1, confirming that `.kiro/hooks/verify-boundaries.json` runs on file save, was closed on 2026-12-03 in a new Kiro IDE 1.5.49 session:
  - The session log records `ContextualHookInvoked` entries for the `verify-boundaries` and `verify-core` hooks on agent saves under `packages/*/src`.
  - A process listing showed `pnpm verify:boundaries` running under the Kiro extension host.
  - The Vitest results record passing boundary and core tests at those times.
  - The hook output itself was not returned to the agent, and the extension log has no hook-specific line.

  For details, see [`.kiro/specs/README.md`](../.kiro/specs/README.md) and [`.kiro/specs/skeleton-crew-hub-and-starter/tasks.md`](../.kiro/specs/skeleton-crew-hub-and-starter/tasks.md).
- **Spec 2 implementation outside Kiro**: The `v0.8.0` Spec 2 deliverables (deterministic verification reports, verdict deltas, `pnpm check:model` CLI, transport/import hardening, and responsive UX polish) were implemented and verified in T3 Code following the tracked `.kiro/steering/` rules (`architecture-boundaries.md`, `engine-correctness.md`, `workbench-ui-and-reports.md`), without fabricating Kiro Spec-mode metadata.

## Specification Honesty Policy

- `.kiro/specs/` holds Kiro-authored specifications with factual execution disclosures (Spec-mode execution vs. Kiro IDE agent sessions).
- This repository contains no fabricated spec execution history, pre-populated Kiro task logs, or artificial human-only authorship claims.
- Repository-level architecture and formal core specifications live under [`docs/ARCHITECTURE.md`](./ARCHITECTURE.md) and [`docs/specs/01-gts-verification-core/`](./specs/01-gts-verification-core/requirements.md):
  - [`requirements.md`](./specs/01-gts-verification-core/requirements.md)
  - [`design.md`](./specs/01-gts-verification-core/design.md)
  - [`tasks.md`](./specs/01-gts-verification-core/tasks.md)
