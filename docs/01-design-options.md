# AAEE • 01 / Design options
23 December 2026 · Neutral design review 01 · Proposed · Desk research only

## Product scope

![How AAEE selects a strategy for each subtask](diagrams/02-allocate.svg)

AAEE is a general-purpose adaptive AI execution engine. A requester specifies the desired result and constraints. The engine derives the work from the request. No application, workflow or output format is predefined.

1. Identify the required outputs and how to verify them.
2. Decompose the objective into independently checkable subtasks when useful. Plan their dependencies, execution order and opportunities for parallelism.
3. Assess each subtask’s complexity, uncertainty, domain knowledge, context needs, risk and verifiability. Select a suitable LLM and supported reasoning effort for that attempt, or use an exact computation where sufficient.
4. Execute within the authorized scope. Review each result against its criteria and verify it with evidence. Correct the cause of failures, change strategy or revise the plan within limits.
5. Assemble and render the requested output. Check the delivered form against the original objective, including completeness and consistency. Report unresolved requirements explicitly.

**Decision to make first** — Who decides whether more intelligence is justified? The planner can suggest work, the allocator selects eligible strategies, and an independent acceptance rule determines whether more work is needed. A single framework owning all three makes it difficult to tell whether the plan, resource choice or acceptance judgment failed.

## What survives from earlier work

| Source reviewed | Retain | Change for this review |
|---|---|---|
| Adaptive-AI-Engine-prompt.txt, especially §§2–8, 12 | Dynamic decomposition, reasoning effort as a separate decision, empirical comparison | Derive each task graph and output contract from the objective. |
| AAEE-ADRs.md, 21 Dec, ADR-001–008 | Separate UI, orchestration, routing, workers, evaluation and output | Evaluate tools only against responsibilities shared across tasks. |
| AAEE-AWS-Architecture.md §§5–6 and AAEE-AWS-ADRs.md 001–018 | Filtering before ranking, atomic reservation, attribution, bounded recovery, optional memory | Preserve behavior. Defer identity, hosting, workflow, storage and transport bindings. |
| AAEE-AWS-Master-Prompt.md, v3 offline companion and AAEE-OFFLINE-DELIVERY-BASELINE.md, 22 Dec | Deliverable acceptance, versioned evidence, separate forecast from measured rework | Prior package lists are plans. No inference about present code completeness. |
| Attached neutral master prompt 1.0, §§4, 7–12, 18 and current owner direction | General engine, portable semantics, eventual G0–G6 | Design review only. All implementation, execution and validation remain closed. |

This is a document comparison. The implementation archives and current code were outside review. Prior target decisions retain their original status within their own scope. Neutral proposals use a new identifier series.

## Pattern decisions

This initial comparison is retained for continuity. [07 · AI design patterns](07-ai-design-patterns.md) expands the grouped patterns into 32 individual evaluations, diagrams and decision criteria. Use that review for the current proposals and [evidence](research/pattern-evidence.md).

Evaluate in this order. Can the mechanism preserve authority and evidence? Does it improve a named failure mode? Is there a simpler sufficient option? What observation would change the choice? Published results motivate candidates. They supply no AAEE performance estimate.

| Pattern | Benefit and fit | Cost or failure mode | Proposed use and reconsideration |
|---|---|---|---|
| Direct deterministic execution | Exact operation with complete inputs | A keyword match can miss intent | Prefer on full contract coverage. Ambiguity goes to interpretation. |
| Fixed chaining | Predictable transformations | Forces work even when unnecessary | Inside a registered capability with fixed semantics only. |
| Planner–executor / orchestrator–workers [1] | Variable subtasks and specialist boundaries | Omitted obligations, coordination cost | Propose a typed graph only when needed. Validate coverage even for one task. |
| ReWOO [2] | Separate reasoning about work from observations | Earlier observations may change later needs | Reference upstream outputs symbolically. Revise at observation boundaries. |
| LLMCompiler-style parallelism [3] | Independent work can overlap | Early dispatch risks acting on a plan still being written | Complete validation before dispatch. Consider streaming only if planning delay dominates and prefixes can be authorized independently. |
| ReAct [4] | Next lookup depends on the previous observation | Tool loops, injection, variable spend | Optional bounded read-only worker. Use explicit tasks for known dependencies. |
| Predictive routing [5] | Avoid unnecessary expensive calls | Uncalibrated preference is a weak proxy for correctness | Start with explicit rules. Reconsider learned ranking with held-out task labels. |
| Reactive cascade [6] | Use observed failure to justify a second strategy | False passes and wasted first attempts | Only with diagnostic feedback, reliable checks and remaining headroom. |
| Adaptive inference effort [7] | Same model may benefit from additional computation | Extra latency, incompatible controls | Treat each supported setting as a candidate. Never infer effort from output length. |
| Evaluator–optimizer / Self-Refine [1,8] | Correct specific deficiencies | Correlated errors can persist | Bounded repair with independent acceptance. Self-critique alone cannot release work. |
| Voting or debate | Diversity may expose ambiguity | Shared errors and duplicated cost | Defer until independent adjudication beats a single stronger attempt on comparable cases. |
| Retrieval and memory | Recover missing evidence | Stale data and cross-scope disclosure | Scoped run artifacts first. Add retrieval on demonstrated recall gaps and memory only with retention authority. |
| Contextual bandit or reinforcement learning | May adapt to changing workloads | Exploration risk and delayed or biased rewards | Defer. Require reliable reward, logged selection probabilities, offline comparison, approval and rollback. |
| Durable state machine | Makes recovery and ownership explicit | More transitions to specify | Required semantics. Distributed hosting requires separate evidence. |

## Framework and software evaluation

The comparison unit is a responsibility. Comparing a workflow runtime with a model router as competing end-to-end engines would obscure the decision. “Prefer” means a design candidate, with no installation, integration, benchmark or license clearance.

| Responsibility | Candidate and strongest case | Limitation and disposition |
|---|---|---|
| Local control | [Python 3.13 graphlib](https://docs.python.org/3.13/library/graphlib.html) with [asyncio](https://docs.python.org/3.13/library/asyncio-task.html) for graph ordering and bounded coordination | Prefer as reference candidate. We must own persistent claims, recovery and cancellation. Async cancellation provides no isolation for untrusted code. |
| Graph framework | [LangGraph](https://docs.langchain.com/oss/python/langgraph/durable-execution) for checkpoints, interrupts and resumption | Strongest competing design. Adopt if it removes recovery complexity while preserving a single authority for reservations and acceptance. Duplicate checkpoint and ledger ownership is the central risk. |
| Distributed workflow | [Temporal](https://docs.temporal.io/) for long-running cross-worker recovery | Defer service operation and replay constraints until multi-host durability is required. Planning and routing remain AAEE responsibilities. |
| Agent runtime | [Pydantic AI](https://ai.pydantic.dev/agents/) for typed agent interaction, [Strands](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/agent-loop/) for model–tool loops | Optional worker adapters. Require visibility and authorization before each nested call. Prefer a single explicit invocation where sufficient. |
| Routing | [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) for routing model traffic | Reopen earlier ADR-003. It could serve eligible requests. AAEE must still decide whether inference is needed, what failure warrants another attempt and whether the goal passed. Avoid hidden rerouting. |
| Provider adapter | [LiteLLM](https://docs.litellm.ai/docs/) for multiple API mappings | Defer until provider diversity warrants it. Require faithful parameter mapping, actual identity, usage and no unaccounted retries. |
| Validation | [Pydantic v2 strict mode](https://docs.pydantic.dev/latest/concepts/strict_mode/) and [JSON Schema 2020-12](https://json-schema.org/draft/2020-12) | Prefer explicit wire schemas plus strict local parsing. Check format and coercion differences. Graph coverage and authority still require semantic checks. |
| Evaluation | [DeepEval](https://deepeval.com/docs/metrics-introduction) for reusable metric experiments | Optional offline comparison. Prefer exact validators where possible. Judge drift and false acceptance require labeled review. |
| Delivery | Format-specific renderers behind a common output contract | Select by requested format. Verify the rendered result against the original criteria. Defer specific libraries until output requirements are known. |
| State | [SQLite](https://www.sqlite.org/lang_transaction.html) for single-host transactions, [PostgreSQL](https://www.postgresql.org/docs/17/explicit-locking.html) for concurrent writers | Prefer SQLite for one coordinator. Single writer can delay admission. Revisit on sustained lock contention or multiple hosts. |
| Artifact bytes | Local immutable files versus database blobs | Files allow large outputs but need orphan recovery. Prefer files plus transactional references. Blobs simplify atomicity for small bounded payloads. |
| Observability | [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) for portable correlation | Prefer compatible fields. Defer exporters. Sampled traces cannot replace the durable ledger. |

**Decision dependency.** If independent recovery across machines is mandatory from day one, reopen the workflow and state choices together. If only one host is required, compare a small controller and LangGraph on the same three paper scenarios first — crash after reservation, revision during execution, cancellation after a possible effect. Reject any proposal that needs two independent answers to “which attempt may commit?”

Before accepting dependencies, record exact versions, release support, licenses including transitive dependencies, maintainer activity, security response, update paths and an exit strategy. Linked software documentation is a moving reference unless versioned. These checks remain open.

## Research references

1. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — practitioner pattern taxonomy.
2. [ReWOO](https://arxiv.org/abs/2305.18323) — decoupled planning and observation.
3. [LLMCompiler](https://arxiv.org/abs/2312.04511) — parallel function dependencies.
4. [ReAct](https://arxiv.org/abs/2210.03629) — interleaved reasoning and action.
5. [RouteLLM](https://arxiv.org/abs/2406.18665) — preference-based routing.
6. [FrugalGPT](https://arxiv.org/abs/2305.05176) — model cascades.
7. [Scaling LLM Test-Time Compute Optimally](https://arxiv.org/abs/2408.03314) — conditional allocation of inference compute.
8. [Self-Refine](https://arxiv.org/abs/2303.17651) — iterative feedback and revision.

The studies use different tasks, budgets and evaluators. Their results cannot establish a universal ranking for AAEE.