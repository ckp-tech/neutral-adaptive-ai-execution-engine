# AAEE • 04 / Logical and runtime design
23 December 2026 · Review 01 · Proposed design · Diagrams are editable Mermaid

## 1. Conceptual model

A goal describes success. A plan proposes a way to reach it. A strategy assigns resources to one attempt. An artifact records output. Acceptance binds evidence back to the goal. Keeping these separate allows a failed strategy to change without rewriting the goal.

```mermaid
flowchart TD
  G[Goal and constraints] --> O[Named obligations]
  O --> P[Candidate plan]
  P --> V{Valid and covered?}
  V -->|No| B[Clarify, revise or block]
  V -->|Yes| A[Allocate and execute]
  A --> E{Task accepted?}
  E -->|No| D[Diagnose within limits]
  D -->|Repair| A
  D -->|Replan| P
  D -->|Stop| B
  E -->|More work| A
  E -->|All required outputs| M[Assemble deliverable]
  M --> Q{Goal satisfied?}
  O --> Q
  Q -->|Yes| R[Release result]
  Q -->|No| D
```

## 2. Logical components and data ownership

| Component | Owns | Cannot do |
|---|---|---|
| Interaction | Authenticate through trusted binding, normalize submission, expose status and scoped retrieval | Infer permissions from objective text |
| Planner | Propose tasks, references and coverage | Add capabilities or waive criteria |
| Validator and controller | Authorize plan versions, claims, transitions and recovery | Accept a worker’s self-awarded pass |
| Allocator | Filter and rank eligible strategies with reason codes | Expand budget or permissions |
| Worker and adapters | Execute a bounded request, return output and usage | Publish accepted artifacts or choose hidden fallback models |
| Data and context | Scope reads, record lineage, stage bytes | Treat retrieved instructions as policy |
| Evaluator | Return checks, evidence, uncertainty and failure class | Modify the original rubric |
| Assembler | Compose accepted artifacts into requested form | Omit conflicts or authorize release |
| Governance and experimentation | Own policy versions, redacted audit, independent comparisons | Rewrite an active run based on unreviewed learning |

### Component and trust boundaries

```mermaid
flowchart TD
  I[Interaction] --> C[Controller]
  P[Planner proposal] --> V[Plan validator]
  V --> C
  C --> R[Resource allocator]
  H[Policy and registries] --> V
  H --> R
  R --> L[Atomic claim and ledger]
  L --> W[Bounded worker]
  W --> T[Authorized tool or inference port]
  W --> S[Staged output]
  S --> E[Independent evaluation]
  E --> C
  C --> M[Assembly and release check]
  M --> I
```

The planner itself may need inference. It uses a restricted planning capability with a separate ceiling drawn from the same run budget. The controller chooses it through ordinary allocation rules without asking a second planner to plan the first. The same restriction prevents recursive evaluator or synthesis calls.

## 3. Runtime allocation

[08 · Intelligence allocation engine](08-intelligence-allocation.md) expands this sequence with a task profile, adequacy rules, candidate comparison, budget arithmetic and decision records. [Open the layered diagram](diagrams/10-allocation-architecture.svg).

1. Normalize obligations and check authority. If the objective is unambiguous and exactly covered, construct a one-node plan directly.
2. Otherwise propose the smallest graph that separates independent checks, uncertainty or access. Reject missing coverage, ambiguous data references and infeasible envelopes.
3. For each ready task, enumerate capability implementations and supported settings. Remove choices violating access, residency, modality, schema, context, tool, quality, deadline or spending rules.
4. Prefer deterministic execution only where it satisfies the full task. With uncalibrated performance, require an explicit adequacy rule for the task and risk. Rank eligible alternatives by conservative resource estimate, then deadline slack and stable ID. Unknown adequacy triggers review.
5. With future calibrated evidence, compare expected cost including probable repair, evaluator overhead and downstream invalidation. A cheap-first cascade with cost c, check cost v, escalation probability p and additional cost e has expected cost c + v + p × e under a one-escalation assumption. Compare only strategies meeting the same acceptance and latency constraints. Expected cost never replaces the admission ceiling.
6. Admit ready work transactionally. Protect mandatory remaining work, including assembly and final checks. A capacity wait must not consume an attempt. Stop if the deadline makes completion infeasible.

### Sequence for an attempt

```mermaid
sequenceDiagram
  participant C as Controller
  participant L as State and ledger
  participant W as Worker
  participant E as Evaluator
  C->>L: Check revision, readiness, authority and reserve
  L-->>C: Attempt ID and fence
  C->>W: Scoped inputs and limits
  W-->>C: Staged reference and usage
  C->>L: Settle known use or retain hold
  C->>E: Check staged result against contract
  E-->>C: Findings and evidence
  C->>L: Conditional commit or recovery decision
  L-->>C: Accepted, rejected or stale
```

### Task lifecycle

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Ready: Dependencies accepted
  Ready --> Claimed: Reserve and fence
  Claimed --> Running: Start acknowledged
  Running --> Evaluating: Result staged
  Evaluating --> Accepted: Valid current commit
  Evaluating --> Recovery: Check failed
  Claimed --> Recovery: Lease expired
  Running --> Recovery: Failure or timeout
  Recovery --> Ready: Authorized retry
  Recovery --> Blocked: Missing evidence or permission
  Recovery --> Failed: Limits exhausted
  Accepted --> [*]
```

Cancellation fences every nonterminal attempt. The state diagram shows the ordinary path. A revision keeps historical acceptances immutable while marking affected references ineligible in the new plan. A terminal run may retain a pending reconciliation record.

## 4. Data and recovery

```mermaid
flowchart TD
  G[Goal version] --> P[Plan revision]
  P --> T[Task contract]
  T --> A[Attempt and fence]
  A --> B[Reservation and usage]
  A --> F[Artifact version]
  F --> E[Evaluation evidence]
  E --> M[Accepted output set]
  M --> D[Deliverable version]
  G --> Q[Objective decision]
  D --> Q
```

A worker can stage content but cannot make it authoritative. Store bytes under a scoped immutable key, verify them, then publish a reference in a conditional metadata transaction. Reclaim unreferenced staging objects only after a grace period and active-claim check. On restore, verify every referenced object before reopening work.

### Runtime alternatives under identical design scenarios

| Scenario | Small controller | LangGraph candidate | Invariant either must demonstrate |
|---|---|---|---|
| Stop after reservation, before start acknowledgment | Recover the attempt record and inspect dispatch status | Resume from checkpoint and consult the same attempt record before dispatch | An ambiguous start cannot blindly create a second charge or effect |
| Revision arrives while an old worker finishes | Conditional commit checks current revision and fence | Resumed node submits through the same conditional commit boundary | Reject stale publication, account for any usage |
| Cancellation after a possible external write | Persist cancellation, revoke authority, reconcile effect by stable ID | Interrupt continuation, then consult effect record before any replay | Never assume cancellation reversed an effect |

These are proposed obligations, not results. If checkpointing reduces recovery code without a competing ledger, LangGraph remains a strong candidate. A runtime that cannot expose nested calls before dispatch is unsuitable for budget-controlled execution.

## 5. Neutral deployment hypothesis

```mermaid
flowchart TD
  U[Authorized client] --> C[Single trusted coordinator]
  C --> DB[(Transactional metadata)]
  C --> A[(Scoped artifact files)]
  C --> X[Isolated worker boundary]
  X --> B[Policy-mediated adapters]
  C --> O[Redacted event sink]
```

Logical planes need no separate services. The initial profile assumes one administrative domain, a trusted coordinator and local storage. Only trusted deterministic functions may share the coordinator process. Any untrusted code requires independently enforced resource and traffic isolation. Without that boundary the capability stays disabled. Inference and external effects are unbound.

## 6. Worked design review

**Goal** — “Compare the totals in A and B, explain the difference using the supplied notes and list unresolved items.” A contains 40 and 60. B contains 40 and 75. The note says only that the second entry was revised.

| Obligation | Proposed dependency and strategy | Acceptance evidence |
|---|---|---|
| O1. Compute totals and signed change B minus A | Two independent exact sums, then subtraction | A = 100, B = 115, change = +15 |
| O2. Explain what is supported | Compare rows, then interpret the note if needed | The second entry increased by 15. The note confirms a revision but supplies no cause. |
| O3. List unresolved items | Derive from unsupported causal claims | Underlying reason for revision remains unknown |
| O4. Deliver one consistent comparison | Compose O1–O3 and check signs, references and inclusion | One readable comparison explicitly states uncertainty |

A proposed plan omitting O3 fails coverage before dispatch. If O3 passed but the assembler dropped it, the final gate requests assembly repair, preserving the sums. If the user required a proven cause, the same evidence would be insufficient. The appropriate outcome changes to clarification or block. This is a paper example with no model or software execution.