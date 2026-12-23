# AAEE • 06 / Review roadmap and decision log
23 December 2026 · Round 01 · Proposed sequence, awaiting joint review

**Current position** — G0 · Review A — Purpose and autonomy. [Product Vision v0.2](02-vision.md) is ready for joint review. No gate passed. No implementation, experiments, repository reconciliation or deployment authorized by this review.

## Start here

Use [01 · Design options](01-design-options.md) for the comparison and [02 · Product vision](02-vision.md#decisions-for-this-review) for the proposed product promise. Review D1 and D2 first. D4 belongs to review B and D3 to review C.

| Decision | Recommendation | Consequence of choosing otherwise |
|---|---|---|
| D1. What counts as success? | All mandatory obligations supported by evidence. Partial results require explicit permission and are scored separately. | Best-effort by default requires clear rules about permissible omissions and incomparable outcomes. |
| D2. How much freedom does a worker have? | Permit observation-driven reasoning within a bounded task. Only the controller changes the plan, grants resources or releases results. | Delegated subplanning requires nested authority, reservation and cancellation rules before it is safe to specify. |
| D3. What is the first operating envelope? | Single trusted administrative domain, one coordinator, scoped inputs, no external writes. Preserve future ports. | Multiple independent hosts or external effects move distributed recovery and reconciliation into the first design. |
| D4. What justifies more intelligence? | Explicit adequacy rules initially, escalation on diagnosed failure, review when evidence is insufficient. | Predictive routing at launch requires representative labels and a trusted cost and quality model earlier. |

**Review A discussion** — Compare [the two requests in the vision](02-vision.md#what-the-requester-experiences) with [the worked design example](04-architecture.md#6-worked-design-review). If the user requires proof of a cause, what should happen when the only available source confirms a revision? Who may authorize access to another source?

## Iteration sequence

![How we review and revise the design](diagrams/03-review.svg)

| Review | Depends on | Work and disagreement to resolve | Exit evidence |
|---|---|---|---|
| A. Purpose and autonomy | Current draft | Review supported goals, success, partials, delegate authority and exclusions | Agreed vision and counterexamples for D1–D2 |
| B. Pattern selection | A | Trace exact, interpretive, mixed, unsupported and uncertain-effect cases. Identify needless inference and missing evidence. | Revised pattern matrix, failure taxonomy and D4 |
| C. Operating envelope and frameworks | A–B | Resolve D3. Compare controller and LangGraph on identical failure stories. Include Temporal if distributed durability is mandatory. Review provider routing versus AAEE allocation. | Named owner for each durable decision, dependency due diligence and revised ADRs |
| D. Architecture and specification | B–C | Define contract schemas, versioning, policy, state transitions, isolation, resource units and reviewer responsibility. Reconcile diagrams with contracts. | Each mandatory requirement has a decision, owner, failure path and future acceptance criterion |
| E. Roadmap agreement | A–D | Review unresolved risks, scope, package dependencies, effort weights and future evidence plan | Explicit shared decision on roadmap and remaining blockers |

Repeat any review when a counterexample changes a premise. No fixed round count. A change in D1 reopens evaluation and metrics. A change in D2 reopens planning, authorization and cost controls. A change in D3 reopens storage, runtime and recovery. A change in D4 reopens routing evidence and quality gates.

## Future milestone dependencies only

G0 remains open pending design agreement and separately authorized source reconciliation. G1 would establish contracts and resource selection. G2 would add durable dependency execution. G3 would add controlled adaptation. G4 would cover complete delivery and user operations. G5 would compare policies. G6 would assess release readiness. Design of acceptance criteria starts now, even where execution evidence belongs to later milestones.

No automatic transition follows review E. The owner must separately open implementation and execution. Platform mapping remains later still.

## Evidence and risk register

| Risk | Owner role | Required evidence before closure |
|---|---|---|
| Planner omits a difficult obligation | Product reviewer | Independent criterion mapping and explicit handling of ambiguity |
| Semantic judge approves unsupported output | Evaluation lead | Reviewed examples, disagreement procedure and false-pass tolerance by risk |
| Framework replay duplicates work | Runtime architect | Single authoritative claim and settlement model for all three failure scenarios in 04 |
| Unauthorized data movement | Security reviewer | Scope model, revocation timing, destination controls, enforced isolation and denial behavior |
| Software dependency becomes a permanent constraint | Engineering lead | Version, licensing, maintenance, compatibility and replacement review |
| Prior implementation differs from documents | Architecture owner | Later authorized source inventory. No reuse percentage assumed. |
| Future 5% target becomes a false readiness claim | Delivery owner | Reviewed weights and change classification. Measure actual unplanned core effort against frozen baseline effort only after integration. |

## Continuity log

- Owner clarification, 23 December 2026 — AAEE is general purpose. Remove the prior application-specific workload and its tool selections from the plan, including optional examples. The objective determines decomposition, per-subtask resource selection, verification and final rendering. This supersedes the earlier optional-workload wording in 01. See 02 for the revised product promise.
- Prior target architecture retained as historical context. Its deployment choices are outside the neutral decision set.
- Current owner instruction takes precedence over automatic progression in the master prompt.
- Round 01 proposes N01–N10 and R01–R13. All are open. No approval is inferred.
- 23 December 2026 · Review A — [Product Vision v0.2](02-vision.md) expands the existing 02 document with examples of completion, worker autonomy, adaptation and outcome measurement. D1 and D2 remain open. The README and this log point to the draft. The review sequence and implementation hold are unchanged.

For each new round record the owner’s decision, the architect’s recommendation, the counterexample or evidence, affected documents, superseded decisions and remaining disagreement. Keep accepted items stable unless new evidence warrants reopening.