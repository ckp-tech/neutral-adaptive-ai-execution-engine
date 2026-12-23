# AAEE • 03 / Architecture decision records
23 December 2026 · All records proposed · Neutral series N · No implementation approval

Each record describes the choice, rationale and alternative, owner, trigger, mechanism and condition for reopening. Numeric citations in N01–N10 refer to 01 Design Options. Source codes in N11–N12 refer to the [pattern evidence register](research/pattern-evidence.md). The records express design judgments, with no comparative runtime evidence.

## N01 • Preserve acceptance independently of the plan

**What** — Freeze a versioned goal with named obligations before dispatch.  
**Why** — A plan-derived checklist can omit the most difficult part of a request and still pass. Freezing introduces a clarification step if the original goal is ambiguous.  
**Where** — Intake owns the goal. Final evaluation reads it independently.  
**When** — Every objective, including one-step work.  
**How** — Link each obligation to a check, evidence and output location. A changed goal requires a new authorized version. A revised plan cannot remove a check.  
**Review** — A report missing a required exception list must fail even if every planned task passed. Reopen for negotiated or evolving objectives.

## N02 • Plan only as much as necessary

**What** — A direct one-node plan or validated finite dependency graph, with bounded revision.  
**Why** — Fixed chains cannot express arbitrary combinations. Unconstrained action loops obscure resource bounds. Graph planning adds overhead for simple requests [1–4].  
**Where** — Planner proposes. Validator authorizes. Scheduler dispatches.  
**When** — Split when inputs, independent checks, privilege separation or useful parallelism justify coordination.  
**How** — Bind input references, not free-form task transcripts. Reject unknown operations and cycles. Replan on new evidence with an explicit invalidation set.  
**Review** — A known exact task requires no model planner. Reopen if discovery repeatedly invalidates whole graphs.

## N03 • Allocate a strategy for each attempt

**What** — Separate capability, executor, model, effort, tools and context.  
**Why** — A fixed agent-to-model table misses exact solutions and different risk levels. Learned routing needs representative labels [5–7]. Rules require maintenance.  
**Where** — AAEE allocator owns eligibility and ranking. A gateway may transport a selected request.  
**When** — Before each attempt including planning, evaluation and synthesis when probabilistic.  
**How** — Apply hard constraints, prefer complete deterministic coverage, then use approved adequacy rules and cost ordering. Preserve requested and actual settings separately. Deny silent substitution.  
**Review** — An unsupported effort setting is ineligible. Reopen ranking when calibrated outcomes permit comparison with conservative rules.

## N04 • Correct the cause and preserve independent judgment

**What** — Allow bounded repair, cascade, replan or review.  
**Why** — Blind retry repeats missing-input failures. Self-review shares failure modes with generation [1,8]. Independent checks add cost.  
**Where** — Evaluator records findings. Controller chooses the next permitted action.  
**When** — After task and final deliverable checks.  
**How** — Route structured failure codes through the recovery table in 05. Require evidence before changing strategy. Stop when further work is inadmissible.  
**Review** — Unsupported assertions cannot pass on fluency. Reopen semantic automation only with labeled agreement and false-pass limits.

## N05 • Keep one execution authority

**What** — Prefer a small single-host controller with transactional state. Keep LangGraph as the primary alternative and Temporal as a distributed option.  
**Why** — One authority simplifies commit and budget reasoning. Owning recovery logic is a real engineering burden. Framework checkpoints could reduce it if their semantics fit.  
**Where** — Control and metadata boundary.  
**When** — Initial single-host design hypothesis.  
**How** — Compare the failure cases in 04. Any runtime must enforce the same reservation, revision and cancellation rules. Never treat progress in two stores as independently authoritative.  
**Review** — Reconsider before approval if a framework can eliminate bookkeeping without a second source of truth, or if multi-host recovery is required.

## N06 • Reserve before dispatch and account after termination

**What** — Claim and reserve in one transaction. Fence obsolete attempts.  
**Why** — Independent balance checks can jointly overspend. Conservative unknown-use holds may reduce throughput.  
**Where** — State and ledger owner.  
**When** — All chargeable attempts and tool calls, including retries.  
**How** — Use a unique attempt key, current generation and bounded envelope. Separate output commit rights from usage settlement. Reconcile once per usage identity even after cancellation.  
**Review** — A stale result must never publish but can still incur cost. Reopen for providers unable to bound or reconcile usage.

## N07 • Isolate execution and effects

**What** — Grant narrow, short-lived operation scopes. Disable external writes in the initial profile.  
**Why** — Prompt instructions provide no reliable enforcement. Blanket worker credentials make downstream actions hard to contain.  
**Where** — Policy and tool boundary outside model control.  
**When** — Before reading data, invoking resources or delivering output.  
**How** — Check actor, tenant, purpose, destination, operation, limits and revocation. Record effect identity separately from attempt identity. An unknown external effect requires reconciliation.  
**Review** — An instruction inside a supplied document cannot add a destination. Reopen write support only with explicit approval and effect recovery semantics.

## N08 • Separate state, artifacts and context

**What** — Prefer transactional metadata, scoped immutable artifact versions and transient context.  
**Why** — Whole transcripts leak unrelated data. Database blobs simplify atomicity but complicate large payload management. Separate files require orphan cleanup.  
**Where** — State store, artifact store and context selector.  
**When** — Every handoff and revision.  
**How** — Stage bytes, verify checksum, then conditionally publish the reference. Recheck access on read. Preserve provenance. Defer cross-run retrieval.  
**Review** — A missing or changed artifact must prevent dependent work. Revisit storage on measured size, contention or retention constraints.

## N09 • Keep portable contracts above local software

**What** — Prefer JSON Schema 2020-12 wire contracts, strict Python parsing and portable structured events.  
**Why** — Framework-native objects ease first integration but couple consumers to runtime upgrades. Multiple schema representations can drift.  
**Where** — Interaction, adapter, configuration and audit boundaries.  
**When** — Before any adapter is selected.  
**How** — Treat wire schema as authoritative for structure. Specify cross-record invariants separately. Require adapter compatibility evidence for unsupported settings, timeout, usage and identity.  
**Review** — No silent field coercion or dropped authority fields. Reopen language and library choices after version, license and lifecycle review.

## N10 • Adapt policies under review

**What** — Separate within-run recovery from cross-run policy promotion.  
**Why** — Updating on raw model scores rewards plausible errors. Frozen rules can age.  
**Where** — Experiment owner proposes, independent reviewer approves, operator promotes.  
**When** — After comparable labeled outcomes exist.  
**How** — Preserve holdout separation, compare matched workloads, record harm by subgroup, version policies and retain rollback.  
**Review** — A lower cost accompanied by unacceptable false passes blocks promotion. Revisit automated tuning only with explicit risk thresholds and oversight.

## Pattern selection

G0.2 · Review B · 23 December 2026 · Both proposed. These records refine the choices in N02–N06 and preserve the current acceptance and authorization rules. See the [pattern catalog](07-ai-design-patterns.md#pattern-catalog).

### N11 • Admit additional intelligence on evidence

**What** — Require a stated risk or diagnosed deficiency, an eligible strategy that can address it and an independent acceptance path before increasing inference cost.  
**Why** — A fixed strongest model wastes exact opportunities. A universal cheap-first cascade risks extra calls and false passes. S13–S16 distinguish predictive selection, escalation after observation and additional computation. All depend on the task and the reliability of the check.  
**Where** — The evaluator records findings, the allocator compares strategies and the controller authorizes expenditure. A worker may request escalation.  
**When** — On initial selection or a bounded reattempt, including planning and synthesis. Missing source, revoked authority and uncertain external effects require separate handling.  
**How** — Record the obligation, prior finding or initial risk, rejected options, proposed change, required evidence, remaining capacity and stop condition. Preserve final-check capacity. Verify against the same criterion and stop when another attempt would repeat the same unsupported assumption.  
**Trade-off** — Independent checks and conservative rules can block useful work. Record false rejections alongside false acceptances.  
**Review** — A missing causal record must never cause a model upgrade by itself. Reopen thresholds and learned ranking after matched evidence for H2–H4 and H6. D4 is still open. Applies to P10–P15, P17–P20 and P25, with R03, R05, R06 and R08.

### N12 • Separate parallel work from delegated authority

**What** — Use a single logical controller and independently checkable tasks. Permit parallel workers on accepted inputs. Defer autonomous peer delegation, debate and multi-model aggregation.  
**Why** — Parallel function scheduling can remove unnecessary waits. Additional decision makers introduce context transfer and reconciliation costs. S04–S06 and S21–S23 address different coordination problems.  
**Where** — The planner proposes partitions. The validator protects coverage and permissions. The scheduler controls release. The assembler resolves outputs against the original goal.  
**When** — Split for meaningful independence, access boundaries or separately verifiable expertise. Prefer one coherent task for tightly coupled judgment.  
**How** — Bind typed inputs and checks per node. Reject parallel operations with conflicting effects. Revalidate any proposed child plan. Start a dependent task only after all its required inputs are accepted under the current revision.  
**Trade-off** — Central coordination can add delay. A distributed implementation may still preserve one logical decision owner.  
**Review** — A rejected ledger input must prevent comparison while an unaffected branch remains reusable. Reopen if D2 permits delegated planning or if H1 and H5 demonstrate a benefit under equal budgets. Applies to P03–P09, P21–P26, with R02, R04, R07 and R08.

The review examples are proposed acceptance criteria. No test or benchmark was conducted.

## Intelligence allocation

G0.3 · 23 December 2026 · Proposed · [Design and decision procedure](08-intelligence-allocation.md)

### N13 • Qualify a strategy before ranking it

**What** — Apply separate eligibility, adequacy and acceptance checks. Begin with an explicit versioned adequacy rule for each supported combination of task class, conditions, executor and settings.  
**Why** — A single complexity score can hide missing evidence or an incompatible setting. A learned quality threshold requires representative data. Rules are inspectable but may reject viable strategies.  
**Where** — The allocator filters and ranks. The evaluator checks actual evidence. An authorized reviewer handles unresolved cases.  
**When** — Apply on every attempt, including planning and synthesis. Exact methods must also cover the full assigned task.  
**How** — Keep declared capabilities, observations, approved rules and live authority separate. Omit unsupported optional controls. Treat unknown adequacy as insufficient for automatic selection. Use conservative cost and time slack among comparable adequate choices.  
**Review** — The [six-candidate example](08-intelligence-allocation.md#worked-example) must distinguish unknown adequacy from denial and an absent effort field from a default setting. Revisit calibrated selection when independent evidence is sufficient. D5 and R03, R06, R11, R12 apply.

### N14 • Protect completion before optional recovery

**What** — Protect outstanding mandatory work and promised fallback capacity before admitting an attempt. Require fresh admission for any unpromised escalation.  
**Why** — Expected cost cannot guarantee affordability. Reserving every possible recovery in advance would unnecessarily restrict parallel work.  
**Where** — The allocator proposes bounded resource needs. The controller and ledger perform the atomic admission in N06.  
**When** — On each claim, nested chargeable action and plan revision. Preserve unknown-use holds through cancellation.  
**How** — Apply the [resource accounting rules](08-intelligence-allocation.md#resource-accounting) independently to each bounded unit. Replace forecasts with reservations without double counting. Recheck current policy and schedule feasibility. Record revocations and reconcile late usage once.  
**Review** — Two concurrent proposals cannot both consume the same headroom. A protected final check cannot fund an optional retry. Reopen the policy if required fallback guarantees change. D6 and R04–R06, R10 apply.
