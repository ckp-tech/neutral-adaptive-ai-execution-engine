# AAEE • 06 / Review roadmap and decision log
23 December 2026 · Round 01 · Proposed sequence, awaiting joint review

**Current position** — G0.3 · [Intelligence allocation engine design](08-intelligence-allocation.md) is ready for discussion. Research has progressed using the earlier proposals as assumptions. No gate has passed. Implementation, tests, model calls and deployment remain on hold.

## Start here

Start with [the worked decision](08-intelligence-allocation.md#worked-example) and [D5 and D6](08-intelligence-allocation.md#open-choices). D1, D2 and D4 remain open from Reviews A and B. D3 belongs to Review C.

| Decision | Recommendation | Consequence of choosing otherwise |
|---|---|---|
| D1. What counts as success? | All mandatory obligations supported by evidence. Partial results require explicit permission and are scored separately. | Best-effort by default requires clear rules about permissible omissions and incomparable outcomes. |
| D2. How much freedom does a worker have? | Permit observation-driven reasoning within a bounded task. Only the controller changes the plan, grants resources or releases results. | Delegated subplanning requires nested authority, reservation and cancellation rules before it is safe to specify. |
| D3. What is the first operating envelope? | Single trusted administrative domain, one coordinator, scoped inputs, no external writes. Preserve future ports. | Multiple independent hosts or external effects move distributed recovery and reconciliation into the first design. |
| D4. What justifies more intelligence? | Explicit adequacy rules initially, escalation on diagnosed failure, review when evidence is insufficient. | Predictive routing at launch requires representative labels and a trusted cost and quality model earlier. |
| D5. What qualifies a strategy as adequate? | Require a versioned rule with a check or sufficient independent evidence. Escalate unresolved cases to review. | An unvalidated score can hide unsupported task classes or settings. |
| D6. When is fallback capacity protected? | Protect mandatory completion and promised recovery. Admit optional retries from remaining resources. | Reserving every alternative reduces concurrency. Assuming every retry will fit can make the final deliverable unaffordable. |

**G0.3 discussion** — [N13 and N14](03-adrs.md#intelligence-allocation) are proposed. Decide what evidence permits an automatic selection and which cases, if any, require a guaranteed recovery allowance.

**Review B discussion** — [N11 and N12](03-adrs.md#pattern-selection) are proposed. Should AAEE spend more on inference only when an independent check identifies a relevant deficiency or an initial risk justifies it? Which subtasks genuinely benefit from separate workers?

**Review A discussion** — Compare [the two requests in the vision](02-vision.md#what-the-requester-experiences) with [the worked design example](04-architecture.md#6-worked-design-review). If the user requires proof of a cause, what should happen when the only available source confirms a revision? Who may authorize access to another source?

## Iteration sequence

![How we review and revise the design](diagrams/03-review.svg)

| Review | Depends on | Work and disagreement to resolve | Exit evidence |
|---|---|---|---|
| A. Purpose and autonomy | Current draft | Review supported goals, success, partials, delegate authority and exclusions | Agreed vision and counterexamples for D1–D2 |
| B. Pattern selection | A for acceptance | Trace exact, interpretive, mixed, unsupported and uncertain-effect cases. Identify needless inference and missing evidence. | Revised pattern matrix, failure taxonomy and D4 |
| G0.3. Intelligence allocation | A–B for acceptance | Review profiles, adequacy, control compatibility, diagnosis and resource admission. | Decisions D5–D6 and strategy selection cases |
| C. Operating envelope and frameworks (G0.4) | A–B and G0.3 | Resolve D3. Compare controller and LangGraph on identical failure stories. Include Temporal if distributed durability is mandatory. Review provider routing versus AAEE allocation. | Named owner for each durable decision, dependency due diligence and revised ADRs |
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
- 23 December 2026 · G0.2 — At the owner's request, Review B proceeded as research using D1 and D2 as working assumptions. [07](07-ai-design-patterns.md) proposes 12 core responsibilities, 11 conditional mechanisms and 9 deferred options. [N11 and N12](03-adrs.md#pattern-selection) are open. D4 awaits joint review. Next proposed design work is G0.3 intelligence allocation, ahead of framework selection. No implementation approval is inferred.
- 23 December 2026 · G0.3 — [08](08-intelligence-allocation.md) expands P12–P15 and D4 into a proposed strategy selection and admission design. [N13 and N14](03-adrs.md#intelligence-allocation) introduce D5 and D6. Numerical examples are illustrative. No decisions were closed. G0.4 is the next proposed framework comparison.

For each new round record the owner’s decision, the architect’s recommendation, the counterexample or evidence, affected documents, superseded decisions and remaining disagreement. Keep accepted items stable unless new evidence warrants reopening.