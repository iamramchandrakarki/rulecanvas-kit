# Kiroween 2026 Skeleton Crew submission draft

## Project description

**Tagline** · Find where rules fail together, replay the shortest counterexample, and check that a repair preserves the intended workflow.

Approval and safety rules can each look reasonable in isolation and still combine into a failure. RuleCanvasKit helps engineers and workflow reviewers find those failures before rollout. Describe a finite state model, the rules that change it, the invariants that must hold, the goal, and the assumptions. The verifier explores reachable states deterministically. It replays the shortest counterexample it finds and reports an inconclusive result when exploration stops at a bound.

One TypeScript foundation powers two browser workbenches in separate folders plus a standalone starter template and static hub (`site/`). [AgentGate](../apps/agent-gate/) replays a five-step approval-policy failure and compares candidate fixes. The comparison makes it clear when a fix blocks legitimate releases along with the violation. [InterlockSim](../apps/interlock-sim/) shows a six-step violation in an educational airlock model. You can inspect the schematic, try a guided repair, and verify that the modeled goal remains reachable. Both workbenches support preset links, model JSON, interactive replay, same-model verdict delta comparison (`VerdictDeltaRow`), and PR-ready Markdown/JSON audit report export (`ExportReportMenu`).

The verification core uses exact integer arithmetic and atomic transitions. Shared packages provide replay, deterministic reports, model transport, and React bindings. Outside the showcase apps, [the Skeleton Crew starter template](../templates/workbench-starter/) models a CI/CD production release gate installed from local package tarballs (`pnpm run pack:local`), and `pnpm check:model` verifies saved model JSON from the CLI (`recomputed-core` provenance). Model verdicts apply within the declared assumptions and exploration bounds.

## How we built it

The root [Kiro workspace](../.kiro/) tracks architectural steering (`.kiro/steering/`), the `boundary-auditor` agent, save-hook definitions (`.kiro/hooks/`), the [release artifact preflight spec](../.kiro/specs/release-artifact-preflight/requirements.md) executed in Kiro Spec mode, and the [Skeleton Crew hub and starter spec](../.kiro/specs/skeleton-crew-hub-and-starter/requirements.md), written and verified in a Kiro IDE agent session. That spec's Task 2.1 was closed after a Kiro IDE session recorded the `verify-boundaries` save hook running on agent edits. A Kiro `semantic_reviewer` session reviewed the shared workbench integration statically. It found that the legacy `createBrowserVerifyWorker` sent a generation value the shipped worker rejects, and we fixed it with regression tests in `b125764`. A separate Kiro CLI session loaded the tracked architecture steering and explained the design boundary it enforces. The [tooling disclosure](./TOOL_ATTRIBUTION.md) describes all recorded activities and how checks were run.

The core uses differential property-based tests against an independent reference evaluator. The package and browser gates check the exported packages and both workbenches outside the development server.

## YouTube upload copy

**Title** · RuleCanvasKit | One Verifier, Two Workbenches | Kiroween 2026

**Description**

RuleCanvasKit finds sequences of rule changes that violate a model's invariants and replays the shortest counterexample. This 64-second demo follows an approval-policy failure in AgentGate, compares fixes that behave differently, and verifies a guided repair in the educational InterlockSim workbench.

- 0:00 AgentGate and the broken approval policy
- 0:09 Replay the shortest counterexample
- 0:19 Compare repairs and goal reachability
- 0:32 InterlockSim and the airlock trace
- 0:43 Apply the guided repair and verify again
- 0:54 The shared TypeScript foundation

Try the RuleCanvasKit hub at https://rulecanvaskit.pages.dev/, AgentGate at https://rulecanvaskit.pages.dev/agent-gate/, and InterlockSim at https://rulecanvaskit.pages.dev/interlock-sim/.

Submitted for Skeleton Crew at Kiroween 2026. Model verdicts apply to the declared models and assumptions. [Source, install instructions, and Kiro usage write-up](https://github.com/iamramchandrakarki/rulecanvas-kit)

## Demo video script

The timestamps follow the accepted 64-second captioned recording. The on-screen column uses the current production labels, checked on 2026-12-03. The recording itself was captured on 2026-11-26 at commit `6eca7cf`, so it still shows two earlier labels:
- The AgentGate comparison button reads **Compare All 5 Presets**. It is now **Compare (5)**.
- After the InterlockSim repair, the recording selects **Verify Interlock Model**. Production now shows **Verify** in the toolbar and **Verify Now** in the outdated-snapshot notice.

The flow and the verdicts are unchanged. Both workbenches can be run from the [same-origin static preview](./releases/workbench-integration.md#preview-the-static-builds).

| Time | On screen | Narration |
| --- | --- | --- |
| 0:00–0:09 | Open AgentGate on **Broken Policy** and show `VIOLATED`. | RuleCanvasKit runs the same finite-state verifier in two different browser workbenches. AgentGate starts with a policy whose rules can combine into a failed safety check. |
| 0:09–0:19 | Replay the five-step counterexample and show the changed state and violated invariant. | Replay the shortest counterexample and inspect how the state changes after each transition. The final state violates the modeled invariant. |
| 0:19–0:32 | Select **Compare (5)**. Highlight the **Goal Reachable** column for **Vacuous Fix** and **Principled Fix**. | The comparison shows why a passing invariant alone can be misleading. The vacuous fix makes the goal unreachable. The principled fix preserves safety and still reaches the goal. |
| 0:32–0:43 | Follow the **InterlockSim** link and show the schematic and six-step trace. | InterlockSim uses the same verification core for a different domain, an educational discrete airlock model. The operator console shows the counterexample and the state of both doors. |
| 0:43–0:54 | Select **Apply Principled Repair**, then **Verify Now**. Show `VERIFIED` and **Goal reachable: Yes**. | Apply the modeled repair and verify again. The reachable states satisfy the invariant and the goal remains reachable. Both results apply within each model and its stated assumptions. |
| 0:54–1:04 | Show the closing card with the shared layers and repository link. | The shared foundation contains the verifier, replay helpers, worker transport, and React adapters. Kiro steering keeps the package boundaries explicit. |

## Extended demo script (110 seconds, not yet recorded)

This script is a plan for a new recording. It does not replace the accepted 64-second video, and it has not been filmed. The on-screen labels match production at `https://rulecanvaskit.pages.dev/`, checked on 2026-12-03. The CLI output matches a local run of `pnpm check:model` on the README's two-step release-gate model.

Prepare these before you record:
- Run `pnpm install` and `pnpm run pack:local` in the repository.
- Copy `templates/workbench-starter` next to the tarballs, install it, and start it with `pnpm dev`.
- Save the README release-gate example as `release-gate.json`.

| Time | On screen | Narration |
| --- | --- | --- |
| 0:00–0:12 | Open `https://rulecanvaskit.pages.dev/`. Show the heading **Rules that look sound individually fail when they compose across transitions.** Scroll to the **AgentGate** and **InterlockSim** panels. | Rules that look fine one at a time can still fail when they combine. RuleCanvasKit is a TypeScript foundation for finding those failures. This hub links to two workbenches built on it. |
| 0:12–0:27 | Select **Open Broken Scenario in AgentGate**. Show `VIOLATED` and `inv_no_confidential_publish`. On the **Trace** tab, step through the five steps with **Next**. | AgentGate models an approval policy for an AI agent. The verifier explores every reachable state and returns the shortest counterexample. In five steps, a draft is approved, a signing secret is added, and the draft is published. |
| 0:27–0:42 | Select **Compare (5)**. Highlight **Vacuous Fix**, which shows `VERIFIED (GOAL UNREACHABLE)` and Goal Reachable **No (Vacuous)**. Then highlight **Principled Fix**, which shows `VERIFIED`, 61 states, and Goal Reachable **Yes**. | Both repairs pass the invariant. The vacuous fix passes only because no release can ever happen. The principled fix blocks the bypass and keeps the release goal reachable. |
| 0:42–0:58 | Select **InterlockSim** in the navigation. Show the six-step `VIOLATED` trace for `inv_containment_seal`. Select **Apply Principled Repair**, show the `OUTDATED` notice, then select **Verify Now**. Show `VERIFIED`, **Goal reachable: Yes**, and the delta row **Previous run: VIOLATED (6 steps) → Now: VERIFIED · Goal reachable: Yes**. | InterlockSim reuses the same verifier for an educational airlock model. A maintenance override opens the inner door in six steps. After the repair, the delta row shows the change from violated to verified. |
| 0:58–1:08 | Select **Export report** and show **Copy Markdown**, **Download Markdown**, and **Download JSON**. Open the Markdown file and show **Provenance: validated-snapshot**. | Each result exports as a deterministic Markdown or JSON report. The report states where its verdict came from. In the browser, it is a validated snapshot of the worker's result. |
| 1:08–1:18 | Return to the hub section **Four packages, one direction**. | Both apps use four shared packages: a dependency-free core verifier, replay and reports, worker transport, and React adapters. Dependencies point in one direction only. |
| 1:18–1:33 | Show the starter template at `?variant=broken` (**Broken gate**, `VIOLATED`), then at `?variant=principled` (**Principled fix**, `VERIFIED`). In a terminal, run `pnpm check:model release-gate.json --markdown`. Show `VIOLATED`, **Provenance: recomputed-core**, and exit code `1`. | The starter template is a third use: a CI/CD release gate installed from local tarballs. The CLI runs the core verifier again on saved model JSON, and its exit code can fail a CI job. |
| 1:33–1:48 | Show `.kiro/steering/`, `.kiro/hooks/verify-boundaries.json`, `.kiro/agents/boundary-auditor.md`, `.kiro/specs/release-artifact-preflight/tasks.meta.json`, and the Task 2.1 record in `.kiro/specs/skeleton-crew-hub-and-starter/tasks.md`. | Kiro steering keeps the core deterministic and domain-neutral. A save hook runs the boundary tests again. Two specs record what Kiro planned and ran. Part of v0.8.0 was built in T3 Code, and the repository discloses this. |
| 1:48–1:50 | Show a closing card with the hub URL and the repository URL. | Verdicts apply to the declared model and its assumptions. |

## Submission checklist

- [ ] Confirm entrant eligibility, project ownership, and registration. Confirm that the project began after October 30, 2026 at 9:00 a.m. Pacific time and disclose any incorporated pre-existing work as required.
- [x] Deploy the verified `v0.8.0` build (`site/`, `agent-gate/`, and `interlock-sim/`) to Cloudflare Pages Production (`389bdf83-77e6-4f09-90f1-c8f8c935cbd8`, `https://rulecanvaskit.pages.dev/`) and confirm signed-out HTTPS access at `/`, `/agent-gate/`, and `/interlock-sim/` without logging in; keep hosting available through January 29, 2027.
- [x] Merge PR [#21](https://github.com/iamramchandrakarki/rulecanvas-kit/pull/21) and record the released `v0.8.0` public MIT-licensed [GitHub repository](https://github.com/iamramchandrakarki/rulecanvas-kit) source SHA (`57bd86da0e1ca64a9ac5690cdf23655e89e35c65`, tag `v0.8.0`) with passing exact-SHA GitHub Actions CI run [`46106983991`](https://github.com/iamramchandrakarki/rulecanvas-kit/actions/runs/46106983991), confirming `apps/agent-gate`, `apps/interlock-sim`, and the root `.kiro/` directory at the released revision (subsequent documentation-only commits do not modify the released application source).
- [x] Confirm Kiro Spec 1 Task `2.1`. On 2026-12-03, a new Kiro IDE 1.5.49 session recorded `ContextualHookInvoked` entries for `.kiro/hooks/verify-boundaries.json` on agent saves. A process listing showed `pnpm verify:boundaries` running under the Kiro extension host, and the boundary test recorded a pass. No hook output was returned to the agent. See the [Task 2.1 record](../.kiro/specs/skeleton-crew-hub-and-starter/tasks.md).
- [ ] Include the English project description, select Skeleton Crew, and attach the factual Kiro usage write-up in Devpost.
- [ ] Upload the demo to YouTube with public visibility. Use English captions and original or authorized media. Keep the runtime under three minutes and test the URL signed out.
- [ ] Obtain maintainer approval and submit by December 4, 2026 at 2:00 p.m. Pacific time.

[Official Kiroween 2026 rules](https://kiroween.devpost.com/rules)
