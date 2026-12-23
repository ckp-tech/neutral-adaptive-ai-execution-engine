# AAEE • 08 / Intelligence allocation engine design

**G0.3 · Draft v0.1 · 23 December 2026 · Design only**

[Product vision](02-vision.md) · [Pattern evaluation](07-ai-design-patterns.md) · [Decision records](03-adrs.md#intelligence-allocation) · [Review log](06-review-roadmap.md)

## The decision

For a ready task, **which authorized strategy has enough capability to meet its obligations, a credible way to verify the result and room to finish the objective?** If none qualifies, the allocator must explain the missing prerequisite. Choosing a model is only one possible outcome.

The proposed starting point is a deterministic decision procedure over typed task requirements and versioned resource facts. It can choose exact code, a bounded model strategy, a plan revision, clarification, review or a stop. It never grants authority or declares its own answer correct.

**The central distinction** is between eligibility, adequacy and acceptance. A model may be permitted to read a document, lack evidence that it can resolve a particular ambiguity, and still produce a plausible answer. Eligibility answers whether it may try. Adequacy answers whether the available evidence justifies trying. Acceptance requires checking what actually came back.

[Worked example](#worked-example) · [Decision procedure](#decision-procedure) · [Resource accounting](#resource-accounting) · [Open choices](#open-choices)

## Logical architecture

[![Five stages of allocation, from task profiling through candidate selection and admission to independent verification](diagrams/10-allocation-architecture.svg)](diagrams/10-allocation-architecture.svg)

[Open the editable architecture diagram](diagrams/10-allocation-architecture.svg)

| Responsibility | Owns | Boundary |
| --- | --- | --- |
| Planner and validator | Obligations, task contracts, readiness, evidence dependencies | May propose a split. Cannot waive a criterion. |
| Task profiler | Required operations, risk, uncertainty and evidence quality | Describes the work independently of the available model names. |
| Registries and context selector | Versioned capabilities, supported settings, scoped inputs and tool facts | A registered option still needs live authority. |
| Allocator | Candidate construction, exclusions, adequacy evidence and ranking | Recommends a single bounded strategy or explains why it cannot. |
| Controller and ledger | Current authority, atomic claim, reservation, cancellation and settlement | Sole dispatch authority. A ranked candidate can lose admission. |
| Worker and transport | Map and execute the chosen request, report actual settings and usage | No silent fallback, hidden retries or unapproved tool expansion. |
| Evaluator and assembler | Validate evidence and verify the final rendered output against the original goal | May request correction. Cannot approve extra spending. |

These are logical components. They can share one process. No decision depends on a specific framework, gateway or deployment target.

## Worked example

> Compare two versions of an internal eligibility guide. Find the changed deadline, explain whether an exception still applies, cite both clauses and list unresolved conflicts.

This example illustrates routing mechanics using fictional rules and costs. It makes no claim about an actual policy, model or benchmark.

| Work | Strategy | Acceptance evidence |
| --- | --- | --- |
| Read both approved versions | Independent scoped reads, if permitted and available | Version identity, complete text and stable clause references |
| Compare two explicit dates | Exact parser and date comparison | Source fields, normalization rules and signed difference. Ambiguous dates require clarification. |
| Interpret conflicting clauses | Governed inference candidate with evidence-bound output | Each conclusion linked to both source passages. An independent reviewer checks applicability and ambiguity. |
| Assemble the comparison | Deterministic composition if no new interpretation is required | Both dates, citations, explicit exceptions and unresolved items survive rendering. |

A single label such as “difficult” for the entire request would hide the exact operations and the need for independent judgment. Focus on the interpretation task.

[![Six fictional candidates evaluated against permission, adequacy and a seven-unit allowance](diagrams/11-allocation-example.svg)](diagrams/11-allocation-example.svg)

[Open the editable allocation example](diagrams/11-allocation-example.svg)

**Assumptions.** The two source passages are present. Policy permits scoped interpretation and requires citations and independent review. No named effort setting is required. In this example, conservative comparison costs equal enforceable candidate ceilings. Time, token and concurrency limits fit unless stated. The unit is illustrative and carries no currency or provider price.

| Candidate | Ceiling | Decision and recorded reason |
| --- | ---: | --- |
| Exact date function | 1 | Exclude for interpretation. It covers the date task only. `CAPABILITY_MISMATCH` |
| A with standard effort | 3 | Withhold from automatic selection. No adequacy rule covers conflicting clauses. `ADEQUACY_UNKNOWN` |
| C with default settings | 4 | Exclude before quality ranking because the location is disallowed. `SCOPE_DENIED` |
| B with no effort control | 5 | Select under the assumed evidence rule. Omit the effort field. `ELIGIBLE_LOWEST_COST` |
| A with extended effort | 6 | Eligible before admission, ranked second. No standby reservation. `HIGHER_COST` |
| D with default settings | 8 | Exclude because only seven units remain for this attempt. `BUDGET_EXCEEDED` |

**Why B wins.** Its assumed rule covers comparison of two supplied clauses with citations and independent review. The lack of an effort knob is immaterial when the contract requires an outcome and no particular setting. The standard setting of A cannot inherit the rule for its extended setting. The letter names convey no quality ordering.

**What happens next.** On a limit of 20, subtract 4 settled, 2 held for unknown usage, 3 reserved for another task and 4 protected for review and delivery. The allocator sees 7. A successful claim reserves 5 for B and leaves 2. If B consumes 4, the ledger releases 1 and leaves 3 available while other balances stay fixed. A further attempt with A extended needs 6 and cannot start. The engine must not spend the protected 4 on escalation.

**Change one fact at a time.**

| New fact | Revised decision |
| --- | --- |
| The request is only to compare explicit, unambiguous dates. | Choose the exact function. There is no reason to allocate a model. |
| The approved contract requires a specific supported effort mode that only A extended maps faithfully. | Exclude B. If the full 7 is still available, consider A extended at 6. |
| A referenced appendix is missing. | Seek the authorized source or ask for it. A more expensive model cannot establish the omitted text. |
| Another task claims 3 units from the same headroom before B is admitted. | Recheck against 4 remaining. Neither adequate strategy fits. Wait only if capacity can return before the deadline. |
| B correctly finds that the clauses conflict. | If the goal asks to list conflicts, this can satisfy the criterion. If a definitive resolution is mandatory, request a ruling or report the block. |
| A reviewer finds an unsupported inference despite complete evidence. | Reassess only the affected claim. A new strategy must pass a fresh budget check. Review or stop when recovery cannot fit. |

## Task profile

A profile describes the work as a set of observable requirements. It does not collapse accuracy, permission, cost and difficulty into one number. Each field carries its source, version and any unresolved uncertainty.

| Dimension | Observable input | How it changes selection |
| --- | --- | --- |
| Operation and output | Exact transform, extract, compare, interpret, generate, synthesize or act. Required type and schema. | Require complete coverage. Split mixed obligations only if each can be independently checked. |
| Reasoning structure | Independent steps, dependencies, exceptions, conflicting facts, search or proof obligations | Distinguish serial dependencies from useful parallelism. More rows alone need not mean more reasoning. |
| Domain and modalities | Vocabulary, specialist requirements, text, tables, images or code | Require relevant capability, input support and a suitable evaluator. |
| Evidence and uncertainty | Present, missing, stale, conflicting or ambiguous inputs | Retrieve, clarify or mark uncertainty before spending more on reasoning. |
| Context and tools | Source versions, estimated tokens, protected instructions, tool schemas and response limits | Bound the full request. Select smaller scoped inputs only if evidence coverage is preserved. |
| Consequence and authority | Classification, authorized location, allowed destinations, effect class and reversibility | Apply hard restrictions and determine review obligations. High consequence can require stronger verification even for simple work. |
| Quality and verifiability | Exact check, source entailment, rubric or human decision | Define how each mandatory property can be checked. No reliable check means review or a block. |
| Resources and feasibility | Deadline, dependency slack, capacity, tokens, attempts, cost and remaining obligations | Discard paths that cannot fit. Limit both the current attempt and the run. |

Use deterministic extraction from the validated task and policy where possible. A model may propose a semantic classification within an authorized interpretation task. The validator records disagreements and applies the stricter unresolved restriction. A worker cannot relabel restricted data or lower risk. If classification itself needs inference, select a registered, bounded interpretation strategy under a predefined rule. Never recurse into an unbounded chain of allocators.

## Candidate representation

One proposed strategy contains a capability version, executor, execution mode, optional model version and location, optional reasoning control, inference limits, scoped context references, tool grants, acceptance check, review requirement and resource envelope.

| Evidence source | Examples | Treatment |
| --- | --- | --- |
| Declared capability facts | Modality, schema, context window, permitted settings, effect contract | Versioned adapter or registry statements. A change can invalidate existing rules. |
| Observations | Independently accepted outcomes, time, usage and failures by task class and setting | Retain sample size, provenance, uncertainty and observation period. Missing evidence stays unknown. |
| Approved policy | Mandatory checks, allowed sets, ceilings, ranking unit and exception rules | Trusted authority distinct from registry facts and worker output. |
| Live state | Availability, revocation, quota, current plan, active reservations | Recheck at claim and before sensitive actions. Historical eligibility is insufficient. |

**Reasoning controls.** Distinguish no control, an explicitly permitted provider default and a supported named setting. A request with no control omits the parameter. Different providers' labels are not interchangeable without a validated mapping. Maximum output tokens bound length. They do not establish reasoning effort or adequacy. A claimed actual setting remains unknown unless the adapter can observe it.

**Two adequacy modes.** Start with reviewed rules scoped to capability, input conditions, task class, model version, setting and verification path. A future calibrated mode may use independently verified distributions for the same scope. A sparse, stale or out-of-distribution estimate falls back to a still-valid rule or review. Do not invent a confidence score. A mandatory numerical reliability threshold requires appropriate evidence. A qualitative rule alone cannot certify it.

## Decision procedure

1. **Establish readiness.** Check active goal and revision, input acceptance, remaining attempts and cancellation. Resolve material ambiguity or missing evidence first. Do not increment an attempt for a scheduling wait.
2. **Construct the smallest relevant set.** Resolve registered capabilities for the task. Generate only supported combinations of model, context, tools, effort and checks. When exact execution fully satisfies the contract and all limits, prefer it. Check a proposed split against the cost and risk of reassembly.
3. **Apply hard gates.** Exclude unauthorized location, tools or effects, incompatible input and output, unsupported settings, unavailable verification and infeasible resource bounds. A low price never compensates for an exclusion.
4. **Establish adequacy.** Retain only methods justified by an applicable rule or sufficient calibrated evidence. If all remaining candidates are unknown, request review or block. An unknown alternative need not prevent another adequately supported choice.
5. **Rank comparable options.** In the initial rule-based mode, prefer lower conservative cost in an approved common unit, then greater deadline slack, then stable strategy ID. If the units cannot be compared, use an explicitly approved priority order or seek review. No implicit conversion between tokens, elapsed time and money.
6. **Claim and reserve.** The controller rechecks the live snapshot, claims the attempt and reserves all enforceable resource dimensions together. A stale recommendation returns to selection. The allocator cannot dispatch.
7. **Execute and check.** Record the requested and actual behavior separately. Reconcile use, stage the artifact and evaluate the criterion. Only an authorized current attempt with accepted evidence can make the artifact available to dependent tasks.
8. **Respond to the finding.** Accept, request evidence, repair, safely retry, change effort or model, replan, request review or terminate. Every chargeable change returns through admission. Do not repeat the same failed action without a changed condition.

### Outcomes when no candidate qualifies

| Observation | Outcome | Condition for resuming |
| --- | --- | --- |
| Missing mandatory evidence or ambiguous meaning | Clarification or authorized retrieval | Input supplied within the allowed wait |
| Capability absent or access denied | Block the path | An approved capability or grant becomes available through the proper authority |
| Reliable check missing or all viable strategies have unknown adequacy | Review | An authorized reviewer resolves the gap or supplies a valid check |
| Busy worker or transient quota conflict | Wait without claiming | Capacity returns with enough remaining time |
| Hard deadline or budget infeasible | Stop with the unmet constraint | A separate authorized change to scope or limits |
| Unknown effect, cancellation or obsolete revision | Reconcile or fence the attempt | No automatic replay. A cancelled run cannot resume by selecting a new model. |

These are allocation dispositions. The controller maps them to the [run outcomes](05-specification.md) and preserves the original acceptance criteria.

## Resource accounting

### Separate cost ranking from permission to spend

For each additive resource r, require the following before admission.

**Settled use + unknown-use holds + existing reservations + new reservation + protected remaining obligations ≤ approved limit.**

All terms must refer to the same unit and disjoint work. Replace the candidate task's prior forecast with its reservation. Do not count it in both places. Protected work includes outstanding required tasks, semantic checks and assembly. A mandatory nested call can consume an earmarked portion of a parent reservation or claim its own share after that portion is released. It must never be free or counted twice.

For a model request, include approved instructions, input, tool descriptions, expected tool responses bounded by contract, output allowance and any separately counted reasoning usage. Respect each adapter's accounting semantics. If reasoning is already included in another cap, do not add it again. Unknown mandatory bounds exclude the candidate. Use integer accounting units and round reservations conservatively.

**Time is different.** A serial dependency adds time. Independent branches can overlap if capacity exists. For each candidate, estimate a feasible schedule with bounded queueing, retries if promised, remaining critical dependencies and final checks. A critical path alone is a lower bound, not a scheduling guarantee. Enforce per-attempt timeout and run deadline separately. Quantile forecasts are not hard bounds.

**Concurrent admission.** If two ready attempts each need 5 and there are 7 available, both may receive recommendations. Only one can reserve 5. The other must re-evaluate from the new balance. Expiring a lease revokes publication rights but does not prove zero resource use. Keep an unknown-use hold until reconciled. Apply a usage identity once, even for a late attempt. Escalate any reported overrun.

### Future optimization objective

For a fixed population of goals and constraints, let π be a routing and recovery policy, C the resource cost of the entire run in an approved common unit and A the indicator of independent objective acceptance.

$$
J(\pi)=\frac{\mathbb{E}_{\pi}[C]}{\Pr_{\pi}(A=1)}
$$

Minimize J subject to required acceptance and quality by task and risk group, independent safety and authorization gates, deadline requirements and hard resource admission. Include failed and cancelled work in cost. Report blocked cases separately and preserve a common denominator across policies. Zero acceptances leave the ratio undefined. Neither abandoning difficult cases nor encouraging false passes should improve a policy's eligibility.

For a first attempt with cost c, check cost v and a single possible escalation costing e including its check, expected spend is c + v + p × e, where p is the probability of that escalation. Reserve the full promised path when required. The [G0.2 break-even example](07-ai-design-patterns.md#a-break-even-example) shows why a low expected value cannot authorize an unaffordable recovery.

A locally cheap choice may increase downstream rework. Compare whole policies on matched objectives before optimizing that quantity. The proposed rule-based selector is a conservative heuristic. It makes no claim of global optimality.

## Adaptation after a finding

| Evidence | Smallest justified change | Disallowed shortcut |
| --- | --- | --- |
| Input missing or an exception was truncated | Reacquire authorized evidence or revise context selection. Recheck coverage. | Assume greater effort can recover omitted facts. |
| Correct inputs but wrong operation or dependency | Correct instructions or propose a validated revision. Invalidate affected descendants only. | Rerun unrelated accepted tasks. |
| Verifier identifies a reasoning error | Compare a supported effort change, another adequate model and a verifiable split. Require a stated reason the change could help. | Treat a failed attempt as automatic permission to use the strongest model. |
| Same failure and no new evidence or strategy | End the loop. Preserve the finding for review. | Spend every remaining attempt on identical requests. |
| Correct parts but defective render | Repair assembly and verify the full deliverable again. | Ask the model to regenerate correct source analysis. |
| Tool times out after a possible effect | Inspect operation identity and reconcile. Preserve any usage hold. | Retry an uncertain external write. |
| Reviewer and model disagree on uncertain evidence | Send the claim and evidence to an authorized adjudicator if available. | Use the generator's confidence as the final judge. |

Planning, verification and synthesis can consume inference resources too. They use the same admission path. An evaluator cannot recursively commission evaluators. The controller uses the approved final check or review route and a finite stop rule.

## Decision record

Each recommendation has a stable decision ID. Append admission, execution and settlement events keyed to that ID. Retain only scoped references and reason codes in operational traces. Never record credentials, hidden reasoning or raw restricted content.

| Record section | Illustrative entry for the worked example |
| --- | --- |
| Scope | Goal G1, plan revision 2, interpretation task T3, attempt proposal 1. These are fictional identifiers. |
| Inputs | Two approved clause references and versions, task profile, criterion IDs, policy, registry and price versions |
| Eligibility | Excluded date method, A standard, C and D with the reasons above. A extended remains a ranked alternative. |
| Recommendation | B, no effort parameter, no external tool, citation check and independent review required |
| Admission | Limit 20, settled 4, hold 2, other reservations 3, protected 4, proposed 5. Controller must recheck before claiming. |
| Actual execution | Unobserved in this paper example. A real record would include actual model and settings where reported, elapsed time, usage basis and any identity mismatch. |
| Evaluation and settlement | No result here. A future record binds criterion findings, evidence, usage identity, remaining holds, output status and next decision. |

A reported model mismatch prevents automatic release and triggers investigation. If identity is required but cannot be observed, exclude the adapter for that task. If optional, record unknown. Never copy a requested value into an observed field.

## Design review cases

These are acceptance criteria for a future authorized stage. No execution is claimed.

| Case | Required property | Trace |
| --- | --- | --- |
| Exact method fully covers the objective | No inference, including unnecessary planning or judging calls | R01, R03 · N02, N03 |
| Model has no effort parameter | Omit it when optional. Reject it when an unsupported control is mandatory. | R03, R11 · N09, N13 |
| Candidate lacks adequate evidence | Prefer a justified alternative or seek review. Never substitute a made-up probability. | R03, R06 · N11, N13 |
| Competing reservations or stale proposal | No double admission, no charge for waiting and no attempt on a revoked grant | R04, R05, R09 · N06, N14 |
| Usage arrives after cancellation | Settle once, preserve unresolved holds and reject publication | R05, R10 · N06, N14 |
| Evidence source changes during repair | Revalidate the plan and affected results. Preserve independent valid artifacts. | R07, R08 · N01, N08 |
| A cheaper policy causes more false passes | Reject promotion even if apparent cost falls | R11, R12 · N10, N11 |

## Research basis and boundaries

The [research register](research/pattern-evidence.md#primary-literature) separates routing before inference (S13), routing and cascading after observations (S14–S15), and inference-time computation (S16). S18–S20 motivate separate checks for revision quality. None supplies AAEE's actual price table, thresholds, provider guarantees or probability of success. The worked policy, numerical example and proposals N13–N14 are design choices, not reported findings from those studies.

## Open choices

1. **D5 · Evidence of adequacy.** Recommend a versioned rule plus independent verification for initially supported task classes. Require quantitative evidence when the contract sets a numerical threshold. Unknown adequacy without an alternative goes to review or a block. Which judgments should always require human acceptance?
2. **D6 · Recovery commitment.** Recommend protecting mandatory completion and review first. Cover a promised fallback before starting. An optional fallback competes for fresh capacity and may be refused. Should any risk class require a guaranteed recovery allowance?

D1, D2 and D4 remain working assumptions. A change to the definition of success, worker authority or the escalation rule reopens the corresponding decision paths. D3 remains with framework and operating-environment review.

The next proposed stage is G0.4. Require each candidate framework to expose pre-dispatch authorization, actual invocation settings, nested usage, cancellation, failed checks and retry behavior. Compare alternatives against the same cases above before choosing software. No implementation, inference or deployment is authorized by this design.
