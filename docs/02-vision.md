# AAEE • 02 / Product vision

**Version 0.2 · Draft for joint review · 23 December 2026**  
G0 · Design review 01 · Review A — Purpose and autonomy

[01 · Design options](01-design-options.md) · [03 · Architecture decisions](03-adrs.md) · [06 · Review roadmap](06-review-roadmap.md)

## The promise

**Give AAEE an objective, the available inputs and the limits it must respect. AAEE works out how to achieve the objective, verifies the result and delivers it in the requested form.** If it cannot finish, it explains what is missing and what would allow progress.

A requester should be able to ask for a comparison, a working change to a program or a decision supported by evidence without choosing a model, assigning agents or designing a workflow. One objective may involve exact calculation, interpretation, independent review and presentation. Each calls for a different kind of work.

The Adaptive AI Execution Engine (AAEE) aims to allocate **the minimum sufficient intelligence** to each part of the work. A strategy is sufficient only if it can meet the relevant quality, evidence, authority and resource requirements. A cheap first attempt can be the more expensive choice when it causes rework downstream.

**The unit of success is one accepted objective.** The requester receives the actual deliverable, the evidence needed to assess it and a clear account of any limitations.

## Product vision at a glance

[![AAEE product vision. The left branches cover the user objective, planning, intelligence allocation and bounded execution. The right branches cover verification, recovery, delivery and learning.](diagrams/04-product-vision.svg)](diagrams/04-product-vision.svg)

[Open the editable SVG](diagrams/04-product-vision.svg) · [Review the two open decisions](#decisions-for-this-review)

## What the requester experiences

Consider two requests using the same inputs. A contains 40 and 60. B contains 40 and 75. The only note says the second entry was revised.

> Compare the totals, explain what changed using the note and list anything unresolved.

A complete answer could read as follows.

> The total rose from 100 to 115. The entire increase of 15 comes from the second entry, which rose from 60 to 75. The note confirms a revision. Its reason remains unknown.

Now change one requirement.

> Compare the totals and prove why the second entry changed.

The arithmetic still holds. The note cannot establish the cause. AAEE should ask for the record explaining the revision if it can be obtained. It should preserve the verified calculations while waiting. If the evidence remains unavailable at the deadline, the objective is blocked unless the requester has authorized partial delivery. More model effort cannot supply a missing fact.

This distinction drives the [worked architecture example](04-architecture.md#6-worked-design-review). The same evidence supports different outcomes because the user asked different questions.

## From task to deliverable

![From user objective to verified output](diagrams/01-engine.svg)

| Stage | What AAEE decides | What the requester can inspect |
| --- | --- | --- |
| Understand | Identify required results, evidence, format, constraints and material ambiguity. | What AAEE understood and any question that affects the outcome. |
| Plan | Keep simple work together. Split work where dependencies, independent checks, expertise or access require it. | A plan linked to the original requirements. |
| Allocate | Select an eligible capability and execution method for each subtask. For inference, choose an appropriate model and supported reasoning effort. | Why a strategy fits the task and what limits apply. |
| Execute | Run independent work concurrently when permitted. Release dependent work only after its inputs pass review. | Progress, resource use and any blocked dependencies. |
| Verify and adapt | Check evidence, diagnose failures and correct affected work within limits. | What failed, what changed and which results remain valid. |
| Deliver | Assemble the requested output and check the rendered result against every mandatory requirement. | The usable result, its acceptance status and unresolved issues. |

Passing every planned task is insufficient if the plan omitted a requirement. If the final comparison drops the unresolved items, AAEE should repair the assembled answer while preserving the verified totals.

## How much intelligence is enough?

Task complexity has several dimensions. A long calculation can be exact and easy to verify. A short request to explain intent can require specialist judgment and evidence that is difficult to obtain.

| Situation | Preferred response | Reason to change course |
| --- | --- | --- |
| A known operation fully covers the task | Use a deterministic method and verify the result. | The operation cannot express the requested meaning or the inputs are ambiguous. |
| Interpretation is required | Select an eligible model using domain fit, context, uncertainty, risk and verifiability. | Evidence shows the current approach misses a material requirement. |
| A reasoning step fails despite adequate inputs | Consider a different decomposition, supported reasoning setting or more capable model. | The expected benefit no longer justifies the remaining time or budget. |
| Evidence, authority or a required capability is missing | Seek the specific input or permission through an authorized path, or stop. | Resume only when the missing prerequisite is satisfied. |

A capability describes what can be done. An agent defines a worker's responsibility. A model supplies inference. A tool performs a specific operation. A workflow coordinates the work. The same capability may use different resources across tasks or attempts.

The [allocation diagram](diagrams/02-allocate.svg) illustrates these choices. Model size, reasoning effort, context and tool access are separate decisions. Their value must eventually be measured against the complete outcome.

## Who relies on it

| Participant | What they delegate | What they retain |
| --- | --- | --- |
| Requester | Planning, execution, verification and bounded correction | The objective, acceptable trade-offs, permitted use of data and consequential approvals |
| Capability author | Scheduling, resource accounting and evidence handling | The capability's behavior, limits, failure modes and validation method |
| Operator | Consistent enforcement and recording of decisions | Approved resources, isolation, operating limits and policy promotion |
| Reviewer | Collection of evidence and identification of gaps | Judgment where evidence is disputed or human acceptance is required |

## Autonomy and human oversight

The proposed boundary gives AAEE freedom to choose **how to work** while preserving the requester's authority over **what counts as success**.

- **Proceed independently** when the objective is clear, the operation is authorized and there is a feasible way to check the result.
- **Ask a focused question** when the answer would materially change correctness, cost, exposure or the desired result. Routine model and worker choices belong to AAEE.
- **Seek approval** before expanding the authorized scope or taking a consequential action that requires consent. Instructions inside an input document cannot grant that consent.
- **Stop safely** on cancellation, exhausted limits, missing authority or an unresolved prerequisite. If an external action might already have occurred, disclose that uncertainty before any repeat attempt.

A worker may adapt its approach within its assigned task and propose a revised plan. The controller checks the revision, budget and permissions before further work. Neither can waive an original requirement to make the result pass.

## What the result means

| Outcome | Meaning for the requester |
| --- | --- |
| Accepted | Every mandatory criterion has supporting evidence and the requested delivery is complete. |
| Partial | The requester explicitly allowed partial delivery. The result identifies what is usable, what is missing and why. It does not count as an accepted objective. |
| Blocked | A required input, permission, capability or feasible resource allocation is unavailable. AAEE identifies the prerequisite for progress. |
| Failed | Work was attempted and permitted recovery was exhausted without meeting the criteria. |
| Cancelled | Further work and publication are stopped. Any unresolved effects or usage remain visible. |

Clarification and review are temporary waiting states with defined expiry. For example, a prepared draft cannot satisfy a request to send it. If delivery is unauthorized, the engine cannot claim that sending succeeded.

## What adaptive means

1. **Before execution**, choose a strategy that fits the objective. A single exact operation can be the whole plan.
2. **During execution**, use observed failures to decide what to change. Missing context calls for better inputs. A faulty plan calls for replanning. A rendering omission calls for assembly repair.
3. **Across executions**, use independently verified outcomes to propose policy improvements. Record which strategies succeeded, how much correction they required and what they cost. Review changes on separate examples before promotion and retain a way to roll back.

Learning from performance does not require keeping personal content across sessions. An active run retains its approved policy version subject to immediate revocation. Workers cannot promote their own policies or grant themselves broader access.

## Product boundaries

**Confirmed direction.** AAEE is a general-purpose, technology-neutral execution engine. It supports new combinations of registered capabilities without requiring the requester to prescribe a workflow. The objective determines the output format. No application, framework, model family or deployment platform defines the product.

**Proposed initial scope.** Support exact computation, interpretation of supplied evidence, mixed tasks, bounded parallel work, verification, recovery and output assembly. Start within one trusted administrative domain, with one coordinator, scoped inputs and external writes disabled. These operating assumptions remain open under D3.

**Deferred decisions.** Multi-host operation, persistent cross-session memory, external actions and provider-specific deployment require separate justification and authorization. Unrestricted execution of generated code is outside the proposed scope. Unsupported work must be identified honestly.

## How we would judge success later

The central hypothesis is that task-aware allocation can reduce the total cost of accepted objectives while meeting the same quality, safety and time requirements. A second hypothesis is that targeted repair avoids repeating valid work. Neither has been demonstrated for AAEE.

| Measure | What to report |
| --- | --- |
| Completion | Independently accepted objectives divided by all submitted objectives in the comparison set. Report partial, blocked, failed and cancelled outcomes separately. |
| Verification quality | False acceptances and false rejections against independent judgments, separated by task type and risk. |
| Resource efficiency | Total resource cost across all attempts divided by accepted objectives. Include planning, review, retries, failed runs and downstream rework. If none pass, report total spend and leave the ratio undefined. |
| Time and recovery | Median and 95th percentile time to acceptance, deadline misses, escalations and repeated work. Report unresolved cases alongside successful ones. |
| Authority | Record any unauthorized action or resource use. A policy that violates authority is ineligible regardless of savings. |

Use matched objectives and constraints to compare exact execution where applicable, fixed strongest and cheapest eligible models, static role assignments, task-aware routing, cascading and effort allocation. Keep evaluation labels independent from policy tuning. Numerical targets await review.

The separate engineering target of approximately 5% future unplanned core rework applies only after a reviewed, effort-weighted baseline is frozen. Planned platform adapters are tracked separately. Corrections to core promises count as rework.

## Decisions for this review

| Open decision | Recommendation | A case the decision must handle |
| --- | --- | --- |
| D1 · What counts as success? | Require verified completion. Allow partial delivery only with explicit permission. | A correct comparison cannot prove an undocumented cause. |
| D2 · How much freedom should a worker have? | Permit bounded local adaptation. Route plan changes through the controller and preserve the original limits. | A worker can suggest another source but cannot authorize access to it. |

Record agreement or disagreement in the [review log](06-review-roadmap.md#continuity-log). D4 covers escalation policy in the pattern review. D3 covers the operating environment in the framework review.

The [proposed ADRs](03-adrs.md) and [behavioral specification](05-specification.md) describe how these promises could be enforced. This revision does not approve those decisions or authorize implementation.
