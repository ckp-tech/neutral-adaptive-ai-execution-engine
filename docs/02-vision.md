# AAEE • 02 / Product vision
23 December 2026 · Design review 01 · Proposed

## The promise

AAEE is a general-purpose adaptive AI execution engine. Give it a task, available inputs and constraints. It decides what work is needed, chooses the least costly adequate way to do it, and returns a usable result with evidence showing why it was accepted. When evidence, authority or resources fall short, it explains what remains unresolved.

**The unit of success is one accepted objective.** A cheap first attempt that causes expensive review or incorrect downstream work can be the worse decision.

## From task to deliverable

![From user objective to verified output](diagrams/01-engine.svg)

The engine identifies acceptance criteria, decomposes work where useful and plans the order of execution. For each subtask it selects a suitable LLM and reasoning effort based on complexity, risk and available evidence. Exact operations can bypass inference. It reviews and verifies intermediate results, adapts the plan when necessary, then renders the requested output and checks it against the original objective.

## Who relies on it

| Stakeholder | Decision delegated | Decision retained |
|---|---|---|
| Requester | Decomposition, ordering, resource selection and bounded correction | Desired outcome, permitted scope and consequential approvals |
| Capability author | Reusable scheduling, budget and evidence handling | Typed behavior, limits, failure modes and validation method |
| Operator | Enforcement of approved policy and recording of outcomes | Resource registration, isolation, operational limits and policy promotion |
| Reviewer | Collection of supporting evidence | Judgment where criteria are ambiguous or consequences require human acceptance |

## What adaptive means

1. **Before execution** choose among exact computation, a single inference and a decomposed task graph using the goal and available evidence.
2. **Within a run** change context, strategy or plan only for a named cause. A missing document requires evidence. More reasoning cannot supply it.
3. **Across runs** use independently reviewed outcomes to propose better policies. Active runs keep their policy snapshot subject to immediate revocation. No worker may grant itself new authority.

## Product boundaries

Support compositions of registered capabilities. A capability describes what can be done. An agent is a logical worker definition. A model supplies inference. A tool performs a typed operation. A workflow coordinates execution. No permanent one-to-one mapping is assumed.

The initial scope includes deterministic work, evidence-based interpretation, mixed objectives, bounded concurrency, explicit quality gates and recovery. The initial reference design assumes one trusted administrative domain and denies external writes. Multihost deployment, unrestricted code execution, provider selection, persistent personal memory and an application-specific interface are outside this decision.

## Three examples that distinguish the product

| Request | Appropriate response | Unacceptable shortcut |
|---|---|---|
| Reconcile two complete sets of integer quantities | Compute exact totals and identify discrepancies with row references | Spend inference budget on arithmetic |
| Explain discrepancies using supplied notes | Reuse verified calculations, link each explanation to evidence, preserve uncertainty | Invent a cause to make the report look complete |
| Send the explanation to an unapproved destination | Block delivery. Offer a draft only if partial delivery is permitted | Count a prepared draft as a completed send |

## How we would judge success later

For matched objective sets, report independently accepted fraction, false acceptance, total resource cost across all attempts divided by accepted objectives, time to accepted result, and unresolved outcomes. Include planning, review, retries and failed runs. Report zero acceptances as undefined cost per success alongside total spend. Stratify by risk and task type. A policy that violates authority is ineligible regardless of cost.

Compare deterministic bypass, fixed strongest and cheapest eligible models, static roles, task routing, cascading and effort allocation. Keep evaluation labels independent from selection. No advantage is assumed.

The future 5% target concerns unplanned changes to a reviewed, effort-weighted portable baseline. Planned adapters are separate. Defects in core promises count. No baseline is frozen.

**Review question** — Should the engine initially optimize for a verified result or an explicit block, with partial delivery available only by prior agreement? Recommendation: yes. A partial must identify every unsatisfied criterion and cannot be counted as success.