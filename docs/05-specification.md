# AAEE • 05 / Behavioral specification
23 December 2026 · Draft 0.1 · Proposed normative requirements for review

“MUST” describes expected future behavior. This is a logical specification. Wire schemas, storage layout, implementation and verification remain open.

## Contract dictionary

All durable records carry schema version, scope, stable ID and creation time. References include version. Amounts use nonnegative integers with named units. Timestamps use UTC. Durations use an explicit unit. Unknown and zero are distinct. Unsupported major versions and unknown authority fields fail closed. Additive optional fields must preserve the prior interpretation.

| Record | Required meaning and constraints |
|---|---|
| GoalSpec | Objective, input references, outputs and format, obligations, uncertainty, classification, deadlines, limits, partial policy, authenticated actor and tenant binding. Requested access can only narrow trusted grants. |
| PlanSpec | Goal version, revision, predecessor, tasks, typed edges, obligation coverage, assembly contract, resource envelope and invalidation reasons. One current revision per run. |
| TaskSpec | Capability, dependencies, typed input bindings, output schema, criteria, domain, risk, uncertainty, context, tool needs, reasoning demand, timeout, attempt ceiling and resource caps. |
| CapabilitySpec / AgentSpec | Versioned behavior, implementation modes, instructions, schemas, validator, limits and permitted tools. No fixed model identity required. |
| ToolSpec | Operation, scope, schemas, effect class, timeout, authorization, approval, idempotency, reconciliation and credential boundary. Deny unspecified operations. |
| ModelSpec | Resource identity, version, location, supported modes, modalities, context and output limits, structured output, tools, reasoning controls, availability and accounting basis. Separate declared capabilities, empirical observations and policy. |
| RoutingDecision | Task attempt, candidate exclusions, selection reason, policy snapshot, requested executor, model and effort if applicable, context refs, tools and reservation. Actual invocation identity and usage recorded separately. |
| Attempt / LedgerEntry | Run, revision, task, attempt, generation, expiry, dispatch status, reservation, usage identity, settled consumption, unresolved hold, effect reference and timestamps. |
| ArtifactSpec | Scoped immutable reference, type, size, checksum, producer attempt, source versions, classification, validation state and access policy. |
| EvaluationResult | Criterion ID, evaluator version, pass/fail/review, evidence references, uncertainty, failure class and repair guidance. Missing evidence cannot pass. |
| AssemblySpec / Result | Ordered required outputs, consistency rules, permitted destination, output schema, final criterion outcomes, actual deliverable reference, unresolved items and terminal reason. |

## Requirements and traceability

| ID / prompt section | Required behavior | ADR | Paper acceptance example |
|---|---|---|---|
| R01 §§2,7.1 | Capture every material obligation. Clarify only when ambiguity changes correctness, authority, exposure or cost materially. | N01 | Ambiguous currency conversion with no rate basis pauses. |
| R02 §7.2 | Check unique IDs, reference existence, types, cycles, fanout, depth, capability registration, coverage and resource feasibility before dispatch. | N02 | Unknown predecessor prevents all task dispatch. |
| R03 §§7.3–8 | Separate deterministic sufficiency, eligibility, strategy selection and transport. Record excluded alternatives. | N03 | A model lacking a mandatory effort control is excluded. |
| R04 §§8–9 | Allow independent ready tasks to overlap within concurrency and budget bounds. Require all predecessors accepted in the active revision. | N05, N06 | A join cannot consume a staged result. |
| R05 §9 | Claim and reserve atomically. Require an active generation for output publication. | N06 | Two requests of six units cannot both reserve from ten. |
| R06 §§7.5,9 | Diagnose failure, cap attempts, elapsed time, tools, tokens, replans and evaluation. | N04 | Missing input prompts retrieval or clarification before any model upgrade. |
| R07 §§7.6,9 | Invalidate changed nodes and transitive dependents. Reuse only with equivalent input versions, contracts, validator, scope and applicable policy. | N02, N08 | A changed note invalidates explanation and report but preserves unaffected sums. |
| R08 §§3,7.6 | Check the actual assembled result against the original obligations and destination. | N01, N04 | Passing task records cannot compensate for an omitted section. |
| R09 §10 | Mediate every resource read and effect. Reject tool requests derived solely from untrusted text. | N07 | Instructions in a source cannot authorize sending it elsewhere. |
| R10 §§9–10 | Bind status, cancellation and retrieval to authorized scope. Revoke commit rights on cancellation. | N06, N07 | A late completion can settle cost but cannot publish. |
| R11 §§7.7,10 | Emit correlated redacted events and distinguish declared, requested, observed and unknown values. | N09 | An unreported actual model remains unknown. |
| R12 §11 | Version data, rubric and policy. Keep held-out judgments independent. | N10 | A policy tuned on evaluation cases cannot claim held-out performance. |
| R13 §§4.4,12–15 | Freeze only reviewed portable scope with effort weights and track later rework independently. | N09, N10 | A core change forced by adapter incompatibility counts as rework. |

## Admission, recovery and stop semantics

For every bounded resource dimension, settled use + unresolved holds + open reservations + proposed reservation + protected remaining work MUST fit the approved limit. The proposed reservation replaces its own prior forecast in remaining work. No double counting. Time feasibility uses the remaining dependency path and available capacity. Unknown required bounds make a strategy ineligible.

The claim transaction verifies active run, current revision, ready dependencies, attempt ceiling, current authority and budget. It records a new fence and expiry. Output publication requires the same current fence, valid lease, current authorization and accepted evidence. Settlement deduplicates by usage identity independently of the publication decision.

**Illustrative accounting** — With a limit of 10 and 3 protected for final checks, reserving 6 leaves 1 available. If cancellation occurs before usage is known, 6 remains held and no new attempt may start. If confirmed use is 4, release 2 and record 4 once. Late output remains ineligible. Actual overruns must be recorded and escalated even if above budget.

| Observation | Permitted next decision | Stop condition |
|---|---|---|
| Missing or conflicting source | Retrieve authorized evidence or clarify | No permissible source or ambiguity unresolved |
| Context overflow | Select smaller verified context or split with preserved references | Required evidence cannot fit |
| Invalid schema | Repair against exact findings within cap | Repeated failure or no headroom |
| Inadequate reasoning | Increase a supported setting or change eligible resource | No adequate candidate or unreliable acceptance |
| Transient service failure | Bounded backoff if retry is safe | Deadline, attempt cap or unknown effect |
| Invalid decomposition | Propose a new revision and invalidate affected outputs | Revision ceiling or uncovered obligation |
| Authorization denial | Stop the prohibited path and explain | No authorized alternative |
| Uncertain effect | Reconcile by stable effect identity | No evidence of outcome requires review |
| Final assembly defect | Repair assembly using valid components | Final check still fails at cap |

Run outcomes are accepted, partial, blocked, failed or cancelled. Clarification and review are waiting states with finite expiry. Accepted requires all mandatory criteria and authorized delivery. Partial requires explicit permission and clear omissions. Blocked indicates missing authority, evidence or feasible resources. Failed denotes exhausted recovery for attempted work. Cancelled means further dispatch and publication are fenced. Preserve unknown-effect warnings in any terminal record.

## Authority matrix and interfaces

| Actor | May | Must never |
|---|---|---|
| Requester | Submit, inspect, cancel and retrieve within scope | Supply authoritative identity or elevate policy through text |
| Planner / worker | Propose tasks or stage bounded outputs | Change grants, budget, rubric or release state |
| Controller | Validate, authorize, reserve, fence and commit | Treat content as a grant |
| Evaluator | Read scoped evidence and issue findings | Modify source artifacts or waive missing criteria |
| Tool adapter | Execute one approved operation with scoped credentials | Infer broader scope or silently repeat uncertain writes |
| Policy owner | Publish reviewed versions and revoke access | Rewrite historical evidence |

Interaction operations are submit with an idempotency key, status by run, cancel by run, and retrieve by authorized result version. Repeating a submission key under the same scope and payload returns the same run. Conflicting reuse is rejected. Cancellation is idempotent. Retrieval rechecks access even after acceptance.

Provider responses must distinguish unsupported settings, refusal, timeout, transport errors, malformed data and unknown usage. Worker boundaries must support deadline and cancellation reporting. Context reads must return authorized versioned sources. Telemetry includes run, revision, task, attempt, policy, reason, timing, usage basis and decision. Exclude raw prompts, credentials and unrestricted content. Operational traces cannot substitute for authoritative audit.

## Allocation refinements under review

The [G0.3 decision record](08-intelligence-allocation.md#decision-record) refines RoutingDecision and Attempt / LedgerEntry without changing their existing identifiers. Proposed [N13 and N14](03-adrs.md#intelligence-allocation) distinguish a recommendation from a live claim, and an optional recovery from a promised fallback. [Design review cases](08-intelligence-allocation.md#design-review-cases) map these refinements to existing requirements. D5 and D6 are open.

## Open specification work

Quantitative limits, risk classes, admissible semantic evidence, review authority, retention, isolation guarantees, exact compatibility rules and contract schemas need review before implementation. No numeric defaults or pass thresholds have been approved.