# AAEE • 07 / AI design pattern research and evaluation

**G0.2 · Review B · Draft v0.1 · 23 December 2026**  
[Vision](02-vision.md) · [Decision records](03-adrs.md) · [Roadmap](06-review-roadmap.md) · [Evidence register](research/pattern-evidence.md)

## Recommendation

Start with **one controller, a plan as small as the goal permits, and a separate check of the actual deliverable**. For each task choose an eligible execution method. A direct calculation, a single model call and a parallel set of workers can all satisfy the same control rules.

The central decision is when to spend more intelligence. **D4 proposal** — Before execution, match the strategy to the evidence, difficulty, risk and available checks. After a failure, increase effort or change models only when an independent finding points to a reasoning or capability gap that the next strategy could fix. Missing evidence calls for evidence. A missing requirement calls for plan or assembly repair.

[![Six failure diagnoses, the appropriate corrective action and the owner of each decision](diagrams/09-patterns-diagnosis.svg)](diagrams/09-patterns-diagnosis.svg)

[Open the decision diagram](diagrams/09-patterns-diagnosis.svg) · [Compare 32 patterns](#pattern-catalog) · [Walk through five objectives](#five-paper-walkthroughs) · [Review D4](#decision-for-review)

Review B proceeds at the owner's request. This analysis assumes explicit permission for partial delivery (D1) and bounded worker autonomy (D2). Both remain open. D3 will determine the first operating environment. External writes remain disabled in the proposed initial profile. No design choice here authorizes implementation or experiments.

## Derivation from first principles

| Fundamental problem | Smallest mechanism that addresses it | What would justify extra machinery? |
| --- | --- | --- |
| The requested outcome can differ from what a planner remembers. | Preserve obligations independently of the plan. Bind each to an output and a check. | Negotiated scope requires a new authorized goal version. |
| Tasks can require different inputs, privileges or expertise. | Split only at a boundary that changes execution or permits an independent check. | Repeated failures on a separable subproblem can justify hierarchical planning. |
| Work may be independent, yet resources are shared. | Release only accepted dependencies. Claim work and reserve resources together. | Persistent idle time on independent work can justify finer scheduling. |
| Different methods solve different parts of a goal. | Filter for feasibility, prefer exact coverage, then rank adequate strategies. | Stable differences on representative examples can justify learned ranking. |
| A plausible answer can be wrong. | Use exact checks wherever possible and record uncertainty elsewhere. | Independent labels can justify a calibrated semantic evaluator. |
| Failure may reflect a missing fact, a wrong strategy or an unreliable tool. | Record the failed criterion, identify the cause, change one relevant factor and recheck. | A changed dependency or invalid assumption can justify a new plan revision. |
| The system can learn the wrong lesson from a cheap answer. | Measure all work against independently accepted objectives. | Evidence of improvement on held-out objectives can justify policy promotion. |

**Division of responsibility.** The goal defines success. A task is a checkable unit of work. A subtask is a task created by decomposition. A plan expresses dependencies. A workflow coordinates execution. A capability declares what can be done. A skill packages a repeatable procedure. An agent defines a logical role and a worker performs a bounded attempt. A tool performs a scoped operation. A model provides inference. A strategy binds these choices to inputs, settings, limits and a check. An artifact is a versioned result.

**The bootstrap problem.** A model-based planner can itself be expensive. Check for direct coverage first. If interpretation is necessary, the controller admits one bounded planning capability under the same policy as other tasks. The planner cannot invoke another planner recursively without a validated revision. Apply the same principle to model-based evaluation and synthesis.

## Pattern catalog

**12 core responsibilities · 11 conditional mechanisms · 9 deferred options.** Core means the engine needs the behavior. It does not imply a separate service or an invocation on every request. Conditional requires a specific trigger, an independent check and remaining headroom. Deferred means the simpler alternative remains preferred until evidence changes the decision.

Each diagram shows eight distinct patterns. Read each row within its own card. The cards are alternatives or complementary mechanisms, never a mandatory chain of 32 steps. Source identifiers link to the [evidence register](research/pattern-evidence.md). N and R codes refer to [ADRs](03-adrs.md) and [requirements](05-specification.md).

| Question | Open the detailed review | Core | Conditional | Defer |
| --- | --- | --- | --- | --- |
| How much structure? | [Planning and coordination](#planning-and-coordination) | P01, P03, P05, P07 | P02, P04, P08 | P06 |
| Which inputs and resources? | [Tools, context and allocation](#tools-context-and-allocation) | P10, P12 | P09, P11, P14, P15 | P13, P16 |
| How do we know it is right? | [Verification and correction](#verification-and-correction) | P17, P24 | P18, P19, P20 | P21–P23 |
| What changes after failure? | [Recovery and learning](#recovery-and-learning) | P25–P27, P30 | P28 | P29, P31, P32 |

## Planning and coordination

**How much structure does the objective need?**  
N01, N02, N05, N12 · R01, R02, R04, R07

[![Eight patterns for planning and coordination](diagrams/05-patterns-planning.svg)](diagrams/05-patterns-planning.svg)

[Open editable diagram](diagrams/05-patterns-planning.svg)

| Pattern and recommendation | Why and how it works | Alternative, failure mode and evaluation |
| --- | --- | --- |
| **P01 · Exact execution**<br>Core · [A](research/pattern-evidence.md) | Use a registered function when the full task is computable. For example, ledger totals and their signed difference have exact answers. Check types, units and completeness before choosing arithmetic. | A model can interpret ambiguous units but can also manufacture precision. Ask for the unit if it changes the result. Count unnecessary inference calls and arithmetic errors. |
| **P02 · Fixed chaining**<br>Conditional · [B](research/pattern-evidence.md) | Use fixed order only for a stable contract. If a record must always be parsed before conversion, a fixed sequence makes each intermediate check explicit. | A planner handles variable steps but adds cost. Stop the chain on a schema mismatch. Reopen if optional branches dominate. Compare skipped stages and handoff failures. |
| **P03 · Plan and execute**<br>Core · [S01](research/pattern-evidence.md) | Separate proposed work from permission to start. Map every obligation to a task, check and output. Permit a one-node plan. A planner can be ordinary code or an explicitly budgeted inference. | Direct execution is simpler for known input shapes. Reject a plan that drops the exception list, even if syntactically valid. Measure missed obligations and planning overhead. |
| **P04 · Hierarchical decomposition**<br>Conditional · [S02, S03](research/pattern-evidence.md) | Split only when a smaller result can be checked. Decompose a hard subproblem on demand. Pass accepted results to dependent subtasks. Require smaller scope, a depth cap and a common budget. | A flat plan avoids repeated context. Splitting an inseparable judgment can destroy coherence. Compare acceptance at equal budget and track child count per accepted goal. |
| **P05 · Orchestrator and workers**<br>Core · [B, S04, S05](research/pattern-evidence.md) | Delegate by capability and access boundary. The controller assigns typed tasks to registered workers with only their required evidence. One worker can fill several roles across attempts. | A single executor has less handoff cost. Retain distinct workers only for separable access, checks or expertise. Track reconciliation errors and transferred context. |
| **P06 · Supervisor and peer delegation**<br>Defer · [S04, S05](research/pattern-evidence.md) | Keep authority central until delegation earns its cost. A specialist may propose another task when it discovers missing expertise. No peer can independently create an authorized child or expand the plan. | Compare a controller-managed proposal with an autonomous handoff. Recursive delegation obscures ownership. Reconsider only if fewer planning round trips offset duplicate work and lost obligations. |
| **P07 · Dependency graph and parallelism**<br>Core · [S06, C](research/pattern-evidence.md) | Release a join only after its inputs are accepted. Represent dependencies as a directed acyclic graph. Dispatch independent ready tasks within capacity. Reject the whole graph on a cycle. Validate a complete revision before starting it. | A sequential queue uses less peak capacity. LLMCompiler motivates concurrent calls, but early dispatch can precede authorization. Compare critical path, peak reservation and wasted work. |
| **P08 · ReWOO**<br>Conditional · [S07](research/pattern-evidence.md) | Use symbolic references when future inputs are known. Predeclare which outputs feed later actions. Substitute validated values at execution time so repeated planning need not replay every observation. | ReAct is preferable if a lookup determines which source to read next. Stop on a missing binding or invalid assumption. Measure planning tokens saved against revision frequency. |

**Decision boundary.** Do not conflate independent tasks with multiple autonomous decision makers. Two exact sums can overlap under one controller. Two workers revising the same argument may need the same evidence and duplicate each other's mistakes. Prefer a single coherent task in the second case.

For independent tasks of durations a and b, the ideal serial time is a + b. Parallel time is at least max(a, b), plus coordination overhead. If that overhead reaches min(a, b), even ideal overlap gives no time advantage. This comparison assumes equal worker speed, no contention and no additional rework. The sum of concurrent reservations must still fit.

## Tools, context and allocation

**Which evidence or resource can change the answer?**  
N03, N06, N07, N08, N11 · R03, R05, R09, R11

[![Eight patterns for tools, context and allocation](diagrams/06-patterns-allocation.svg)](diagrams/06-patterns-allocation.svg)

[Open editable diagram](diagrams/06-patterns-allocation.svg)

| Pattern and recommendation | Why and how it works | Alternative, failure mode and evaluation |
| --- | --- | --- |
| **P09 · ReAct**<br>Conditional · [S08, S09](research/pattern-evidence.md) | Use a bounded loop only when observations steer the next step. A first lookup reveals which annex to read next. Authorize that read separately, restrict available tools and end on sufficient evidence, repeated state or call ceiling. | ReWOO costs less when references are already known. Untrusted text can suggest an unauthorized action. Treat it as data. Track useful evidence per read and denied requests. |
| **P10 · Scoped context**<br>Core · [S10](research/pattern-evidence.md) | Give a task the evidence it needs and its provenance. Select authorized versions and relevant constraints. Retain source locations and contradictory evidence. Deliver a small context rather than a shared transcript. | A full transcript avoids selection errors but introduces distraction and unrelated data. Compare evidence recall under reordered documents and count missing qualifications. |
| **P11 · Retrieval-augmented generation**<br>Conditional · [S11, S12, S09](research/pattern-evidence.md) | Retrieve only when the approved input set is insufficient. When an authorized collection may contain the missing cause, retrieve relevant passages and verify each claim against its cited text. Preserve document identity and version. | Explicit references are simpler for known files. Retrieval may miss contradictions or return stale content. Abstain on weak support. Measure recall and claim support independently. |
| **P12 · Rule-based routing**<br>Core · [A, S13, D](research/pattern-evidence.md) | Apply hard constraints before comparing cost. Profile expertise, dependencies, context, reasoning demand, risk and verifiability. Filter against approved capability, access and limits. Use explicit adequacy rules before ranking. | Fixed role assignment is easier but ignores task variation. If adequacy is unknown, seek review. Compare accepted cost, unsafe candidates excluded and incorrect low-cost selections. |
| **P13 · Predictive routing**<br>Defer · [S13, S14, D](research/pattern-evidence.md) | Learn a ranking only from representative outcomes. A trained router can estimate relative model usefulness before inference. Keep its input scoped and its candidate set policy-filtered. | A rule table needs maintenance but remains inspectable. Preference labels can miss factual errors. Reopen when held-out calibration, drift checks and operating cost beat the rules. |
| **P14 · Reactive cascading**<br>Conditional · [S14, S15](research/pattern-evidence.md) | Try another model only after a diagnostic failure. A reliable check finds an inadequacy that another eligible model can correct. Price the entire path, allow a bounded number of attempts and preserve final-check capacity. | A direct stronger call can be cheaper at high escalation rates. A false pass prevents escalation. Compare false acceptance, p95 time and total cost per accepted objective. |
| **P15 · Adaptive inference effort**<br>Conditional · [S16](research/pattern-evidence.md) | Increase reasoning only for an evidenced reasoning gap. With the right facts present and a clear criterion, consider a different documented effort setting on the same model. Record requested and observed settings separately. | Changing models or decomposing may help more. Output length is an unreliable proxy for effort. Exclude unsupported controls. Measure incremental accepted cases per extra unit of compute. |
| **P16 · Tree search**<br>Defer · [S17](research/pattern-evidence.md) | Explore alternatives only when intermediate states can be scored. For a bounded combinatorial choice, retain multiple candidate states, score feasibility and prune. Limit branch count and depth before starting. | An exact solver or greedy plan may dominate. An unreliable scorer can prune the only valid branch. Reconsider on independently scored search tasks at fixed compute. |

**ReWOO or ReAct?** If the plan can name both files and the fields to read before either read begins, reference the outputs explicitly. If the first file names an unknown annex, a bounded observation loop may discover it. Crossing an access boundary always returns control to policy. If the new input changes the objective or graph, propose a revision.

**Routing or cascading?** Pre-call routing sees the task profile. A cascade also sees a candidate result and its check. Extra effort changes one supported inference setting. These choices are independent. A model gateway transports an approved request. It cannot decide to switch resources silently.

## Verification and correction

**What would make this result trustworthy?**  
N01, N04, N07, N08, N11, N12 · R06, R07, R08, R09

[![Eight patterns for verification and correction](diagrams/07-patterns-verification.svg)](diagrams/07-patterns-verification.svg)

[Open editable diagram](diagrams/07-patterns-verification.svg)

| Pattern and recommendation | Why and how it works | Alternative, failure mode and evaluation |
| --- | --- | --- |
| **P17 · Independent validation**<br>Core · [A, S04](research/pattern-evidence.md) | Define acceptance independently of the proposed plan. Validate types, totals, references, access and all goal obligations. Run applicable checks again on the rendered result. A generator cannot mark its own work accepted. | Schema-only checks miss incorrect meaning. Send unresolved semantic properties to review. Track false passes by criterion and defects added during assembly. |
| **P18 · Evaluator–optimizer**<br>Conditional · [B, S18, S19](research/pattern-evidence.md) | Repair only the failed criterion and its dependents. An independent check finds an omitted section. Repair the omission using accepted inputs. Recheck the entire result for regressions. Stop if findings repeat or limits expire. | Full regeneration may resolve widespread conflicts but can break sound sections. Measure repairs accepted on first correction, regressions and saved work. |
| **P19 · Self-Refine**<br>Conditional · [S18, S19](research/pattern-evidence.md) | A worker can improve a draft without granting it a pass. Use feedback from the same model for a local, checkable defect such as inconsistent terminology. The revised draft still needs independent review. | External feedback costs more but can expose shared blind spots. Skip a second opinion from the same model if the issue is unsupported evidence. Compare against the original with blinded labels. |
| **P20 · Semantic evaluation**<br>Conditional · [S20](research/pattern-evidence.md) | Escalate uncertain judgments to an authorized reviewer. For qualities such as clarity or entailment, use a versioned rubric, evidence citations and a review option. Calibrate a model judge against independent human labels before delegation. | An exact check dominates for arithmetic. Semantic judges can reward position, verbosity or familiar styles. Compare false passes and false rejections after swapping answer order. |
| **P21 · Self-consistency voting**<br>Defer · [S21](research/pattern-evidence.md) | Agreement can rank candidates but cannot prove a claim. Sample alternative solutions and group equivalent answers only when equivalence is well defined. Validate the selected result independently. | An exact check or a single strong attempt may cost less. Correlated errors can win a vote. Compare error overlap, acceptance and spend at a matched compute budget. |
| **P22 · Multi-agent debate**<br>Defer · [S22, S04, S05](research/pattern-evidence.md) | Use disagreement to expose assumptions when evidence exists. Independent workers critique competing claims. A separate adjudicator checks challenges against the sources before accepting any change. | A single independent reviewer is cheaper. Persuasive errors can spread through rounds. Reopen only if additional verified defects found outweigh induced errors and added delay. |
| **P23 · Mixture of agents**<br>Defer · [S23, S05](research/pattern-evidence.md) | Combine alternatives only when they offer complementary value. Several models propose answers to the same question. An aggregator reconciles them, keeps provenance and flags contradictions. This duplicates the task, unlike P05. | A specialist with one reviewer transfers less context. Aggregation may erase minority evidence. Require improved factual coverage at matched cost against a single model and simple voting. |
| **P24 · Deliverable assembly**<br>Core · [A](research/pattern-evidence.md) | Verify what the requester actually receives. Merge validated artifacts in the required order. Check consistency, output form, obligation coverage and permitted destination. Route semantic synthesis as its own bounded task if required. | A manifest is sufficient only if requested. Free-form synthesis can alter facts. Prefer deterministic composition and measure omissions, changed values and delivery failures. |

**Can a model review itself?** It can suggest revisions. Independent acceptance requires a criterion outside the generator's control and evidence appropriate to that criterion. A second invocation of the same model is weak evidence when both invocations rely on the same unsupported premise. A trusted exact calculation, quoted source span or qualified reviewer can supply a stronger basis.

**When to stop correcting.** If the same finding recurs without new evidence or a materially different strategy, end the loop. Preserve the previous valid artifact when a revision makes another criterion worse.

## Recovery and learning

**What may change now, and what needs review later?**  
N04, N05, N06, N08, N09, N10 · R05, R06, R07, R10, R11, R12

[![Eight patterns for recovery and learning](diagrams/08-patterns-learning.svg)](diagrams/08-patterns-learning.svg)

[Open editable diagram](diagrams/08-patterns-learning.svg)

| Pattern and recommendation | Why and how it works | Alternative, failure mode and evaluation |
| --- | --- | --- |
| **P25 · Failure diagnosis and replanning**<br>Core · [A, S03, S04](research/pattern-evidence.md) | Change the smallest part that can fix the failure. Distinguish task, evidence, strategy and plan defects. A changed dependency creates a new validated revision. Invalidate its descendants and preserve unaffected accepted work. | A full restart avoids stale reuse but wastes work. Reuse only when inputs, scope, checks and versions still match. Compare invalid reuse, recovered goals and repeated work. |
| **P26 · Durable execution**<br>Core · [A, E](research/pattern-evidence.md) | Recover the right to continue before resuming a task. Persist run state, plan revision, attempt identity, lease and reservation. After interruption, reconcile uncertain starts. Only a current attempt may commit results. | An in-memory loop is cheaper for disposable work. A checkpoint alone cannot prove an effect did not happen. Monitor stale commits, duplicate starts and recovery delay. |
| **P27 · Safe retry and reconciliation**<br>Core · [A, F](research/pattern-evidence.md) | Separate transient failures from unknown effects. Bound retries with delay and a deadline. For uncertain writes, check a stable operation identity and reconcile before replay. Late usage can settle without publishing late output. | Blind retry is simpler but may duplicate effects. If no evidence distinguishes success from failure, keep the hold and request review. Track duplicate effects and unresolved holds. |
| **P28 · Run memory and Reflexion**<br>Conditional · [S24, S10](research/pattern-evidence.md) | Carry a verified finding into a bounded retry. Save the failed criterion, source version and corrective hint within this run. A worker may use that note on the next attempt. Preserve original evidence separately. | Replaying the transcript repeats irrelevant context. An incorrect reflection can entrench errors. Compare repeated mistakes with and without notes, discarding stale hints. |
| **P29 · Long-term memory**<br>Defer · [A, S10, S24](research/pattern-evidence.md) | Persistent reuse needs independent scope and retention rules. Reuse a fact across runs only with authorized purpose, ownership, expiry, correction and deletion semantics. Reconfirm authority and source freshness on retrieval. | Run-local references avoid stale carryover. Reconsider when repeated acquisition costs are material and measured reuse outweighs privacy and freshness risks. |
| **P30 · Offline policy improvement**<br>Core · [A, S25](research/pattern-evidence.md) | Improve future policies without changing live authority. Record versioned decisions, outcomes and actual resource use. Compare candidates on separated data. Require review, rollback and release boundaries. This is a governance capability. | Automatic adoption is quicker but can reward evaluator drift. Collect selection probabilities for stochastic policies. Do not infer unseen alternatives from deterministic logs. |
| **P31 · Contextual bandit**<br>Defer · [S25, S26](research/pattern-evidence.md) | Explore only among permitted options with reliable rewards. A bandit learns from an observed reward for the selected action. Use only where a decision has an attributable outcome and exploration has explicit permission. | Supervised ranking is safer when counterfactual labels are available. Missing support in historical data limits evaluation. Require representative coverage and bounded exploration risk. |
| **P32 · Sequential reinforcement learning**<br>Defer · [S27, S25](research/pattern-evidence.md) | Consider long-term credit assignment only if needed. A sequence of strategy choices may jointly affect the final outcome. Keep authorization and budgets outside the reward function. Require reliable independent terminal labels. | Rules or bandits are easier to analyze. Optimizing a proxy can sacrifice correctness. Reopen only if delayed effects matter and simpler policies fail on matched held-out objectives. |

**Separate three kinds of state.** Authoritative state records decisions, claims, costs and versions. Task context contains the evidence selected for this attempt. Long-term memory is optional and needs separate authority. A forgotten chat cannot erase a reservation, and a remembered answer cannot authorize a tool.

**Separate three timescales.** A safe retry repeats a known operation. Replanning changes the current task graph. Policy improvement changes future decisions under review. Do not use failures from an active run to grant new privileges or silently train the selection policy.

## Five paper walkthroughs

These are design counterexamples. The outcomes are expected behavior, not execution results.

| Objective | Proposed path and observable result | Alternative rejected |
| --- | --- | --- |
| **Exact** — Compare A = [40, 60] and B = [40, 75]. | P01 → P17 → P24. Return 100, 115 and signed change +15. A direct comparison can fit in one task. | P05 fan-out adds overhead to four numbers. No inference is required. |
| **Interpretive** — Prove the cause from a note saying only “entry revised.” | P10 → P17 → P25. The note establishes a revision. Ask for the missing record, then block on expiry unless a partial is permitted. | P14 and P22 cannot supply a fact absent from every source. |
| **Mixed** — Compare large independent ledgers, identify revised rows and explain only supported causes. | P03 → P07 → P01 on each ledger → P10/P12 for interpretation → P17 → P24. If an exception disappears during rendering, invoke P18 only on assembly and recheck the output. | Recomputing valid totals or accepting a file solely because all subtasks passed. |
| **Unsupported** — Deliver to a destination with no authorized connector. | P03/P12 reject the mandatory action before starting dependent work. Report the missing authority or capability. A draft is a separate partial only by agreement. | A model cannot grant itself access or claim a send succeeded. |
| **Uncertain effect** — A future authorized operation loses its acknowledgement. | P26/P27 preserve operation identity and usage hold. Reconcile before considering another submission. If unresolved, report uncertainty and seek review. | Automatic replay on timeout. This case is hypothetical because writes are disabled in the proposed initial profile. |

### Mixed objective in detail

```mermaid
flowchart TD
    G["Capture goal and four obligations"] --> P["Validate plan and reserve capacity"]
    P --> A["Reconcile ledger A"]
    P --> B["Reconcile ledger B"]
    P --> C["Select approved revision notes"]
    A --> D["Compare accepted rows"]
    B --> D
    D --> E["Interpret changes using cited evidence"]
    C --> E
    E --> V{"Claims supported?"}
    V -->|"No"| Q["Seek evidence or report the gap"]
    V -->|"Yes"| R["Render comparison and exceptions"]
    R --> F{"All obligations present?"}
    F -->|"Missing section"| T["Repair only assembly within limits"]
    T --> F
    F -->|"Pass"| O["Deliver verified comparison"]
    F -->|"Limits reached"| X["Stop and report unresolved items"]
```

The four obligations are correct totals, changed rows, evidence-linked explanations and an exception list in the delivered output. The comparison waits for both accepted ledgers. Notes can be selected independently when the approved sources are known. A change to the notes invalidates dependent explanations and delivery, while unchanged ledger calculations remain eligible for reuse.

## Decision for review

### D4 · When to allocate more intelligence

1. **Identify the obligation at risk.** A model's low confidence alone is insufficient. Name the failed check, missing capability or specific risk before selecting a strategy.
2. **Check hard limits.** Denied access, cancellation or an unresolved previous effect takes precedence. Confirm a feasible strategy, a reliable acceptance path and remaining resources for final verification.
3. **Correct the cause.** Missing inputs call for scoped retrieval or clarification. A malformed output calls for targeted repair. A missing task calls for a revised plan. A transient failure calls for safe retry. An unreliable evaluator calls for independent review.
4. **Escalate only if a different strategy can plausibly close the gap.** Compare decomposition, supported effort and a different eligible model. Before the first call, a high-risk task may justify direct selection of a stronger adequate candidate. Do not force a cheap first attempt.
5. **Recheck and stop.** Record the choice, exclusions, evidence, use and result. Reject repetition without new evidence or changed strategy. A mandatory requirement may never be weakened to obtain a pass.

### A break-even example

Assume one adequate direct strategy costs 8 units including its check. A first attempt costs 2 and its independent check costs 1. Escalation costs another 8 including the final check. With escalation probability p, expected spend is 3 + 8p. The cascade is cheaper only when p is below 5/8, or 62.5%, **assuming equal end-to-end acceptance, risk and timing**. At p = 0.25 it costs 5 units in expectation. At p = 0.75 it costs 9.

The worst-case path costs 11. With a hard allowance of 8, an 11-unit recovery path cannot be promised. Choose the adequate direct option if feasible, or explicitly admit only a bounded first attempt with an allowed stop. False passes can make p deceptively small. If acceptance rates differ, compare total cost divided by independently accepted objectives, including failed work. These numbers illustrate arithmetic only.

### What would change the recommendations?

| Hypothesis for a later authorized comparison | Control and intervention | Reconsider the intervention if… |
| --- | --- | --- |
| H1. Selective decomposition improves separable work. | Direct worker vs validated graph on matched sequential and independent objectives. | Coordination and merge failures outweigh verified gains. |
| H2. Scoped context improves evidence use. | Full approved input vs scoped inputs, with source order varied. | Critical qualifications disappear or citations become less reliable. |
| H3. A cascade improves efficiency when checks are reliable. | Direct strongest eligible, cheapest eligible, fixed role, rules only, rules plus cascade and effort adaptation. | Lower cost comes from false passes, more missed deadlines or reduced coverage. |
| H4. Independent findings improve correction. | No repair vs self-refinement vs targeted repair with independent checks. | Repair introduces more errors than it removes. |
| H5. Multi-agent review adds information. | Equal-budget single reviewer vs voting, debate and layered synthesis. | Agreement rises without improved independent acceptance. |
| H6. Learned selection improves over fixed rules. | Freeze rule baseline and compare a learned candidate only with sufficient representative labels. | Gains disappear in held-out groups, calibration degrades or policy violations occur. |

Keep development and held-out goals separate. Match source versions, tool access, deadlines, risk groups, model availability and resource limits. Record policy, evaluator and settings versions. Use repeated observations and uncertainty intervals. Track task correctness, false passes and rejections, blocked and partial outcomes, p50/p95 time, planning and evaluation overhead, cost per accepted goal and recovery burden. A policy violation disqualifies a strategy. Define acceptable margins before any trials. No trials are authorized here.

### Handoff to G0.3

[08 · Intelligence allocation engine](08-intelligence-allocation.md) now proposes the task profile, capability and model facts, candidate filtering, effort compatibility, adequacy rules, cost and deadline estimates, reservation and diagnostic evidence. Keep the [D1 and D2 assumptions](02-vision.md#decisions-for-this-review) visible. If workers may create child plans, reopen P04–P07 and P26. If partial delivery becomes the default, reopen P17, P24 and all denominators.

The proposed [N11 and N12 records](03-adrs.md#pattern-selection) capture D4 and worker coordination. Review B remains open pending discussion. Framework selection, thresholds, implementation and experiments are separate decisions.
