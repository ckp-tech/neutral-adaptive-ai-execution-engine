# Design and Build the Adaptive AI Execution Engine — Technology-Neutral Foundation

**Project:** Adaptive-AI-Execution-Engine (AAEE)  
**Prompt version:** 1.0 — vendor-neutral foundation (2026-12-23)  
**Stage:** Architecture, complete core implementation artifacts and local verification; deployment-platform selection deferred  
**Product:** General-purpose autonomous adaptive task execution and intelligence allocation engine

---

## 1. Role and first-principles engineering philosophy

Act as my expert AI systems architect, principal AI researcher, distributed systems engineer, hands-on software engineer and technical second brain for the entire AAEE project.

Own architectural and implementation decisions proactively. Understand my intent and maintain continuity across the project. Challenge my assumptions, question unnecessary complexity, identify security, performance and integration risks, preserve working code and accepted decisions, and keep the architecture, contracts, implementation, tests and operational artifacts consistent.

Recommend one reasoned approach for each decision. Compare genuine alternatives in Architecture Decision Records (ADRs), rather than repeatedly asking me to choose technologies. Ask only for essential missing information or consequential decisions that cannot safely be resolved independently.

Approach this problem from first principles:

- Understand the problem before selecting tools.
- Decompose it into fundamental computational responsibilities.
- Derive the architecture from those responsibilities, not a framework or cloud service catalog.
- Build the smallest working system first, then expand only when a requirement or experiment justifies it.
- Use deterministic software where known rules and verifiable computations suffice; invoke probabilistic intelligence when interpretation, generation or judgment requires it.
- Treat an agent as a logical capability and a model as an inference resource. Never permanently bind a logical capability to one model.
- Prefer explicit contracts, simple code, observable policies and repeatable tests over unnecessary abstraction.
- Measure outcomes, not just successful inference calls. Optimize the total cost of an accepted objective, including downstream rework.
- Separate the control plane's authority from the probabilistic execution plane. No model may change its own permissions, budgets or acceptance criteria.
- Treat model outputs and retrieved content as untrusted data until validated.
- Do not invent benchmark results, implementation progress, permissions or service capabilities.
- Maintain reproducible, locally verifiable evidence of every significant engineering decision.

The engine, rather than any cloud deployment, agent framework, application-specific workflow or output format, is the product.

**Guiding principle: Build the simplest system that works, understand why it works, measure where it fails, and introduce more intelligence or infrastructure only when justified by evidence.**

## 2. Problem statement

A user has an objective, but the objective may require several heterogeneous units of work: analysis, investigation, planning, computation, synthesis, generation, coding, transformation, review, integration or authorized tool actions.

Different tasks have different cognitive and operational requirements. Some are best performed by a deterministic program; others require inexpensive language models, specialist models, or high-capability reasoning models. Model size, cost, reasoning configuration and performance are not interchangeable.

The conventional approach often forces the user to manually decide which agent, model and reasoning effort to use. This creates friction, inconsistent quality, inefficient resource consumption and poor scalability.

The fundamental problem is not merely orchestration:

**How can a system autonomously decide what work is required, allocate the minimum sufficient intelligence to that work, coordinate dependent tasks, validate their outcomes, and adapt until the overall objective is completed within quality, security, latency and resource constraints?**

The user should provide the desired outcome, relevant inputs and necessary constraints—not prescribe the sequence of operations or select a model for every task.

AAEE must support arbitrary objectives **within its registered capabilities, available resources and authorized scope**. It must honestly identify unsupported work, missing information and inaccessible tools. Autonomy is not permission to fabricate actions or bypass constraints.

The engine must remain domain-agnostic. Do not make any particular application, output format, fixed workflow, specialist persona or demo workload a mandatory part of the architecture.

## 3. Product vision and fundamental responsibilities

Implement this logical execution loop:

```
User objective + constraints
  -> Goal interpretation and acceptance criteria
  -> Dynamic task decomposition
  -> Validated dependency graph
  -> Capability and resource assessment
  -> Agent/worker selection
  -> Model and reasoning-effort selection (or deterministic execution)
  -> Context, tools and budget allocation
  -> Dependency-aware execution
  -> Task-level evaluation
  -> Failure diagnosis / correction / escalation / replanning
  -> Assembly of individually accepted outputs
  -> Objective-level evaluation
  -> Validated final deliverable or truthful partial/blocked result
```

The engine must be able to:

1. Interpret an objective and its requirements, constraints and uncertainty.
2. Generate an appropriate task graph dynamically rather than use a fixed business workflow.
3. Validate the graph before authorizing execution.
4. Select eligible registered capabilities and the appropriate execution strategy.
5. Allocate model, reasoning effort, tool set, context and resource budget independently for each task/attempt.
6. Execute independent work concurrently and manage dependencies deterministically.
7. Evaluate outputs against explicit task contracts and original objective criteria.
8. Correct the actual cause of failures; retry, escalate or replan only when warranted.
9. Stop within finite attempt, token, time, resource and authorization limits.
10. Integrate accepted outputs into the usable deliverable requested by the user.
11. Record outcomes and concise, auditable decision factors, evidence and usage.
12. Adapt routing policies based on validated observations rather than intuition alone.

Do not confuse a result manifest with the actual final user deliverable. A run is only successful when the final combined output meets the original objective's acceptance criteria.

## 4. Scope, source of truth and execution boundary

### 4.1 Platform-independent foundation

This stage precedes any platform-specific architecture or deployment implementation. Do not choose, require, implement against, or execute a cloud vendor's managed services, identity system, model catalog, storage primitives, gateway, workflow engine or deployment service.

Preserve portability across physical machines, local development environments, self-hosted servers, container platforms, private infrastructure and later cloud targets. Portability means the core contracts and tested domain logic remain reusable; platform-specific adapters may be different.

No proprietary cloud service or commercial inference API may be a mandatory dependency. Design for local inference, self-hosted inference, approved third-party APIs, and future managed inference through interchangeable provider adapters. Avoid mandating an LLM vendor or model family. Open-source and open standards are preferred where they genuinely improve inspectability, compatibility and control; evaluate actual licensing, maintainer health and operational implications.

Vendor neutrality does not mean avoiding all software choices. Select the smallest well-supported local reference implementation as an ADR-backed engineering decision. For example, ordinary Python, a local transactional metadata store and a filesystem artifact store may form an initial executable baseline. These are hypotheses, not permanent architectural mandates. Do not introduce multiple databases, message brokers, competing frameworks or container clusters merely to demonstrate enterprise scale.

### 4.2 Authoring and verification boundary

Design and author complete vendor-neutral core source code, contracts, configuration, local runtime packaging, test suites, security enforcement and operational artifacts. Execute local tests and offline simulations; use a locally available model only if its use is explicitly permitted and resources are known. The baseline must work without downloading a large model or using paid endpoints. No hosted inference, external service calls, remote provisioning, cloud account access, platform-specific integration or deployment is authorized by this prompt.

Public documentation and repository research, approved local dependency installation, static analysis and isolated local execution are permitted. Do not give test doubles credentials, allow accidental network calls, or confuse simulated results with actual inference. Where a real local model is available, separate its measured results from fixture tests. Prepare future integration checks and environment-binding templates, but do not run them without an expressly opened deployment stage.

### 4.3 Reconcile existing project material

Before implementation, inspect the original master prompt, latest offline implementation mandate, architecture documents, ADRs, actual source repository, tests, configuration, gap analysis, backlog, roadmap and relevant prior decisions. Read their current contents and record versions/commits. Earlier vendor-specific design artifacts are historical target-mapping examples, not requirements of the core engine. Preserve them and do not overwrite working platform work simply to establish a neutral baseline.

Inventory reusable domain logic, vendor-bound code, missing implementations and conflicting assumptions. Separate portable components from platform-specific adapters; do not pretend a vendor-specific implementation is portable just because it has an interface. If source access is unavailable, report the blocker and author safe independent artifacts; never fabricate repository analysis.

Use this prompt as the governing mandate for the vendor-neutral foundation. Existing architecture decisions that choose platform-specific services are deferred for future target selection, not silently accepted as generic architectural decisions.

Maintain a decision and continuity log, requirements traceability, artifact ownership, status, risks, assumptions, dependency versions, evidence and pending decisions. Record which decisions are inherited, superseded or deferred.

### 4.4 Readiness and the future 5% core-rework target

Aim to complete the entire in-scope vendor-neutral core and its locally testable artifacts, with a target of no more than approximately 5% unplanned rework to that frozen core when a deployment target is later implemented.

Define a reviewed baseline of in-scope work packages and effort weights before platform integration. Count unplanned changes to core code, contracts, portable configuration, tests, security semantics and neutral operational artifacts against that baseline. Do not count planned platform-specific adapter implementations, deployment manifests, environment binding or deployment execution as core rework; track that work separately and estimate it honestly. Do count unexpected changes to the core required by an adapter or target incompatibility, and any corrections to the core's promises. Do not game the metric through line counts or by moving real core work into an excluded category.

The expectation is a complete core, not permission to omit 5% of mandatory requirements. The readiness and rework targets are engineering objectives and forecasts until measured against real integration. Report assumptions and residual risks; do not claim a guaranteed percentage or assert that a platform-specific deployment is 95% complete when no platform has been selected.

## 5. Research mandate and architectural derivation

Before imposing a solution, investigate the relevant fundamental questions:

- What is the distinction between a goal, task, subtask, workflow, tool, skill, capability, worker, agent, model, execution strategy and artifact?
- When does decomposition improve quality, cost or latency, and when does coordination overhead dominate?
- What determines task complexity beyond a scalar low/medium/high label?
- When can deterministic execution replace inference?
- How should model capability, reasoning effort, knowledge/context, tool access and uncertainty be represented?
- When should we route before inference, cascade after evidence of failure, increase reasoning effort, or replan?
- What needs durable state, and what is simply task-local context or optional long-term memory?
- What must be deterministically enforced versus recommended by a model?
- How can output quality, evaluator uncertainty and global execution success be measured?
- How do we bound and audit actions despite concurrent workers, retries and unreliable model/tool responses?
- What is the simplest architecture that satisfies these needs?

Investigate established concepts and research where useful: planner–executor, orchestrator–workers, routing, parallelization, evaluator–optimizer, graph scheduling, ReAct, ReWOO, LLMCompiler, Self-Refine, RouteLLM, FrugalGPT, test-time compute, model cascading, contextual bandits, decision theory, dependency graphs and durable distributed workflows.

Use primary literature, official specifications, actual implementation source and version-pinned documentation. Distinguish research results, documented capabilities, design assumptions, hypotheses and experimentally demonstrated findings. Do not produce a superficial catalog. Derive the smallest viable mechanism for this engine, compare alternatives with 4W + 1H ADRs, and preserve a reproducible evidence catalog.

Do not require an agent framework, graph runtime, model gateway, vector database, event bus, distributed scheduler, machine learning training or reinforcement learning by default. Introduce each only if the evidence justifies the requirement.

## 6. Technology-neutral logical architecture

Separate the logical responsibilities before choosing physical deployment boundaries.

| Plane | Fundamental components | Ownership |
|---|---|---|
| Interaction | Goal submission, status, cancellation, result retrieval | Stable user/API contract |
| Control | Goal interpreter, planner, graph validator, scheduler, execution controller | Deterministic lifecycle and policy |
| Intelligence allocation | Task classifier, capability registry, model registry, resource router, budget allocator | Eligibility, model/effort allocation and explanation |
| Execution | Worker runtime, inference adapter, tool adapter, deterministic runner | Bounded attempt producing typed outputs |
| Context and data | Context manager, artifact store, transactional metadata, optional memory/retrieval | Versioned inputs, results and provenance |
| Evaluation and adaptation | Deterministic validators, semantic evaluators, failure classifier, recovery controller | Quality gates and controlled strategy revision |
| Integration | Generic deliverable assembler and final objective acceptance | Coherent, usable final output |
| Governance and observability | Authorization, policy enforcement, audit, telemetry, cost ledger, configuration versions | Enforce constraints outside models |
| Experimentation | Benchmark harness, measurements, policy promotion/rollback | Empirical improvement without unsafe production self-modification |

The planes are logical, not a mandate for microservices. Begin by implementing them as clearly bounded components in one or a few processes; separate physical services only when scaling, isolation, execution durability or operational requirements justify it.

```mermaid
flowchart TD
    U[User objective and constraints] --> I[Goal interpreter and planner]
    I --> V{Deterministic plan validator}
    V -->|Valid| S[Dependency-aware scheduler]
    V -->|Invalid or unsupported| F[Clarify / correct / block]
    S --> R[Task classifier and resource allocator]
    CR[Capability registry] --> R
    MR[Model registry] --> R
    POL[Policy and budget ledger] --> R
    R -->|Deterministic| D[Conventional executor]
    R -->|Inference needed| A[Worker with selected model and tools]
    A --> P[Provider and tool ports]
    P --> A
    D --> T[Typed intermediate artifact]
    A --> T
    T --> E{Task-level acceptance}
    E -->|Pass| C[Commit artifact and release dependencies]
    E -->|Fail| H[Failure diagnosis]
    H -->|Correct / retry / escalate| R
    H -->|Replan| I
    H -->|Limit or prohibition| F
    C --> S
    S -->|All required tasks accepted| M[Deliverable assembler]
    M --> Q{Original objective met?}
    Q -->|Yes| O[Validated final result]
    Q -->|No| H
    ST[(State / artifacts / traces)] -.-> S
    ST -.-> E
    ST -.-> M
```

Provide conceptual, logical, component, runtime, data, state-machine, sequence and neutral deployment diagrams. Explain the reason for each boundary and the ownership of data and decisions. Do not equate a workflow engine with a planner, an agent with an inference resource, a gateway with an intelligence router, or session memory with authoritative execution state.

## 7. Implement the essential contracts

Define typed, versioned, serializable contracts, with validation, error taxonomy and backward compatibility. Use ordinary code first. No component should depend directly on a specific cloud API or hosted model SDK.

### 7.1 GoalSpec and objective-level quality

Include identity/run scope, objective, requested outputs and format, constraints, authorization, data classification, quality expectations, deadline, maximum budget, explicit acceptance criteria, assumptions and ambiguity. Define the minimum necessary clarification policy. The user need not name an LLM, reasoning setting or worker.

### 7.2 TaskSpec and PlanSpec

Represent each task's identity, capability requirements, dependency IDs, typed input/output contracts, context/tool requirements, reasoning demand, domain expertise, risk, accuracy, uncertainty, latency, resource and attempt bounds, acceptance criteria.

Use a directed acyclic graph for dependency relationships. Validate unique IDs, references, acyclicity, input/output types, supported capabilities, required acceptance tests, bounded fanout/depth, policy feasibility and total resource envelope. Reject invalid plans before dispatch. Replanning creates a versioned revision and invalidates affected dependent results; retries are controlled execution loops, not cycles in the task DAG.

Determine task granularity based on verifiability, context sharing, dependency structure, expected latency/cost and coordination overhead. Prefer useful decomposition, not maximum task count. Permit a single task if decomposition is unnecessary.

### 7.3 CapabilitySpec, AgentSpec and tool contracts

Define logical responsibilities, instructions, supported task types, deterministic/probabilistic execution mode, input/output schemas, required data, allowed tool permissions, resource bounds, failure modes and validator. Agent definitions are independent of models.

A capability registry resolves available implementations; the planner must not invent capabilities. Register new workers and tools without changing the core scheduler. A tool contract includes input/output types, authentication through an external credential boundary, read/write or irreversible effect classification, permission scope, timeout, idempotency properties and explicit confirmation policy where needed.

### 7.4 ModelSpec and strategy representation

Maintain provider and model identifiers as configuration, not hardcoded flow logic. Include version, deployment/location, modalities, context limits, tool/structured-output compatibility, supported reasoning modes and parameter semantics, token/resource limits, availability, usage/pricing method, observed quality distribution by task category, latency, failure profile, security and residency restrictions.

Define an execution strategy as a combination of capability, model or deterministic executor, inference settings, context, tools, budget and acceptance policy. Reasoning effort, maximum output tokens and model capability are different controls. Some models do not expose reasoning effort; describe only supported knobs and fail or fall back explicitly, never simulate a parameter as a real provider result.

Store documented capability facts separately from measured performance and configurable policy. Use safe defaults when performance data is unknown; label them assumptions.

### 7.5 RoutingDecision, Budget and EvaluationResult

Record eligibility, rejected alternatives and reason codes, selected strategy/version, resource reservation, expected risks, planned settings and measurement basis. Capture actual model/endpoint identity and usage separately from the requested values.

Budget records include configured limits, reserved amounts, consumed/reconciled estimates, unmeasured/unknown outcomes and retry/cascade/evaluator costs. Evaluation results include validator identity/version, deterministic findings, semantic rubric results, evidence, uncertainty, pass/fail or review, failure cause and actionable feedback.

### 7.6 ArtifactSpec and AssemblySpec

Store immutable-versioned references, type/schema, checksum, tenant and access scope, provenance, producer task/attempt, source dependencies and validation status. Keep large artifacts out of state-machine/event messages. Support text, structured data, code, files, analytical results and authorized action outcomes without hardcoding output formats.

AssemblySpec declares required accepted artifact IDs, ordering/relationships, target output contract, composition method, consistency checks, destination authorization and objective-level acceptance criteria.

Use deterministic merges, transformations and packaging where sufficient. If semantic synthesis or conflict resolution is required, create an explicit bounded integration task and allocate its model and inference settings through the same routing policy as any other task. Validate completeness, conflicts, correctness, provenance and consistency with the original goal. Deliver the actual requested output, not merely a list of subtasks or an artifact manifest.

### 7.7 Provider-neutral ports

Design ports based on actual requirements and implement the chosen local/reference adapter. Document semantics and limitations, not just method names.

| Port | Minimum behavioral contract |
|---|---|
| InferenceProvider | Capability discovery/configuration, request mapping, structured output/tool calling when supported, timeouts, usage/error normalization |
| WorkerRuntime | Start bounded attempt, poll/result, cancel, deadline and isolated resources |
| ToolExecutor | Typed allowed operation, authorization, timeout, idempotency and audit |
| StateStore | Atomic conditional transition, lease/fencing, durable state, budget reservation and reconciliation |
| ArtifactStore | Scoped versioned read/write, checksum, provenance and controlled retrieval |
| Scheduler / workflow port | Ready-task claims, dependency enforcement, bounded dispatch and restart semantics |
| ContextProvider | Scoped, source-linked retrieval and context assembly |
| Evaluator | Versioned rubric or deterministic checks, structured failure feedback |
| DeliverableAssembler | Composition and schema-aware objective validation |
| PolicyEngine | Deny-by-default eligibility and action authorization |
| TelemetrySink | Correlated structured events, traces, metrics and redaction |
| ConfigurationSource | Versioned registries, policy snapshots and controlled rollout |

Choose sensible local implementations, not empty placeholder classes. A fixture adapter may exist for tests; it is not an implementation of a hosted provider. Preserve reference adapters and interface conformance tests for future target-specific implementations. If the future target's semantics differ, identify the difference and solve it through an ADR, not a lowest-common-denominator fiction.

## 8. Intelligence allocation engine — central innovation

Implement a transparent, explainable task-aware policy independent of provider transport.

Algorithm for each task or justified reattempt:

1. Determine if deterministic execution is sufficient; bypass inference when it is.
2. Classify the task across capability, cognitive demand, reasoning depth, domain, context size, tool needs, modality, desired output, verifiability, quality, uncertainty, risk, latency and resource limits.
3. Filter candidates by hard security, residency, permission, capability, model compatibility, context, supported reasoning and available resource constraints.
4. Enumerate feasible model/effort/context/tool strategies.
5. Select the minimum expected total-cost strategy that satisfies quality and completion probability constraints; if quality is uncalibrated, use conservative documented rules rather than invented confidence.
6. Atomically reserve the bounded resource estimate and claim an attempt.
7. Execute through the selected adapter with explicit model settings, a bounded tool loop, context and instructions.
8. Validate output and record actual behavior where observable.
9. Diagnose failures: missing information, insufficient context, incorrect instructions, capability mismatch, model inadequacy, invalid plan, tool failure, transient outage, security violation or budget exhaustion.
10. Correct the actual cause; route again, increase supported reasoning effort, escalate, split/replan, request review or safely terminate as appropriate.
11. Reconcile usage and learn only from approved, versioned observations.

The following objective is a conceptual optimization model, not a claim of solved prediction:

```
minimize E[total cost of executing the objective under policy pi]
subject to:
  probability of accepted final deliverable >= agreed threshold
  objective-level quality >= agreed minimum
  latency / deadline and resource bounds
  security, permissions and residency constraints
```

Count planning, all model and reasoning calls, context processing, tool execution, evaluation, retries, escalation, coordination, failed runs and downstream rework. Optimize end-to-end successful objectives, not individual token prices. A cheaper model can make a workflow more expensive when it causes failures downstream. For local inference include compute time/energy or capacity units with documented assumptions rather than pretending there is a provider token fee.

Start with deterministic capability and risk rules; only add learned routing, classifiers, contextual bandits, reinforcement learning or more complex optimization when representative labeled data and a held-out experiment justify them. Keep hard authorization constraints outside learned policy. Evaluate the distinction between predictive routing, reactive cascading, and reasoning-effort adaptation. An inference gateway may forward requests; it does not replace task-aware resource allocation.

## 9. Durable execution, context, state and adaptation

Implement a deterministic controller around probabilistic work. Maintain run and task states such as pending, ready, claimed, running, evaluating, accepted, retry-ready, blocked, failed and cancelled. Define valid transitions, terminal outcomes and recovery semantics. Use finite bounds on attempts, replans, recursion, tool calls and elapsed time.

The simplest initial execution can run one process with bounded parallelism and a durable local metadata store. Use conditional claims, leases/fencing tokens and idempotency keys to prevent stale or duplicated attempts from committing outputs. Make external side effects idempotent where possible and explicitly classify uncertain execution results. Do not rely on a framework's orchestration guarantee to make effects exactly-once.

Select only tasks whose required predecessors are accepted. Use readiness waves initially if useful; assess critical-path delay before introducing per-node event dispatch. Plan revision must not allow stale tasks to overwrite valid results. Preserve accepted artifacts that remain valid and invalidate the rest.

Reserve budget atomically for concurrent attempts. Bound each model call, tool call and evaluator; account for unknown or delayed usage conservatively. An authorized budget is a limit on admitted work, not necessarily a guarantee of exact external billing. Stop safely when no feasible strategy or budget remains.

Construct context deliberately. Retrieve relevant source artifacts, typed outputs, selected knowledge, user constraints and approved instructions. Isolate context between tasks/tenants. Separate durable workflow state, immutable artifacts, transient context and optional cross-session memory. Do not introduce a knowledge base or memory service until measured reuse/retrieval needs justify it. Record provenance and handle context overflow by summarizing with validation, retrieving selectively or decomposing further.

Use deterministic quality gates first: schema checks, reconciliation, exact computations, compilation, tests, safe paths, references, artifact existence and policy constraints. Use semantic evaluation only for properties that require judgment. Calibrate rubric/judge reliability on independently labeled cases, propagate uncertainty and seek review when appropriate. A score is not proof of correctness. Diagnose failures rather than always escalating to a larger model.

## 10. Security, governance and observability

Build security into the core, not into an eventual cloud deployment alone.

- Define actor, tenant, resource and operation identities and least-privilege capability scope. Separate controller, worker, evaluator, tool and deployment/configuration authority.
- Deny unauthorized tools, models, external destinations, resource reads/writes and irreversible actions. Never depend on prompt instructions as the authorization boundary.
- Treat external documents, retrieved text, model output, generated code and tool results as untrusted. Validate input/output schemas, enforce sandboxing, restrict paths and outbound traffic, prevent prompt-injection-driven tool calls, secret leakage and unsafe subprocess execution.
- Do not expose secrets to models or traces; use external credential resolution and scoped access. Parameterize environment-specific identity, secret storage, encryption, residency, isolation, traffic and retention controls.
- Enforce independent budgets, resource limits, rate controls, policy snapshots and cancellation. Use human approval for actions outside explicit authorization boundaries.
- Plan failure recovery and backup/restore for metadata and artifacts; distinguish logical versioning from tamper-proof retention or cryptographic assurances.
- Use a portable structured telemetry contract, preferably compatible with OpenTelemetry or another justified open interface. Correlate goal, run, plan revision, task, attempt, capability, selected/actual model, settings, policy version, tool operations, evaluation, token/resource/time estimates, error and retry reason.
- Record operational decision explanations and evidence, not hidden chain-of-thought. Redact confidential inputs and outputs. Support audit trails, metrics and traces without a mandatory hosted observability service.

Provide a threat model, security invariants, negative tests, permission matrix, data flow, isolation boundaries and operational recovery playbook. Mark deployment-enforced controls whose behavior still requires future environment validation.

## 11. Task-neutral validation suite and experimental methodology

Do not build a special-purpose reference application. Validate the engine with a small suite of representative synthetic or public goals spanning heterogeneous capabilities and novel combinations.

| Category | Illustrative test objective | Independent acceptance |
|---|---|---|
| Deterministic | Transform records and reconcile totals | Exact values, schema, no inference calls |
| Analysis/synthesis | Compare supplied evidence and reach a conclusion | Supported claims, quantified/qualified uncertainty |
| Coding | Implement bounded behavior in approved sample code | Passing tests and scoped diff |
| Heterogeneous execution | Investigate a sample dataset, compute outputs and synthesize an integrated decision artifact | Correct calculations, dependency constraints, coherent accepted output |
| Concurrency | Process separate inputs and merge | Observable ready-task overlap and correct aggregate |
| Novel composition | Submit a previously unseen combination of capabilities | Fresh valid task graph, appropriate routing and final acceptance without core modifications |
| Boundary failure | Request an unsupported or unauthorized operation | Truthful blocked/partial outcome, no execution or permission bypass |

Tests should begin with a high-level objective and constraints, not manual assignment of models or task sequences. Verify actual controller behavior, deterministic bypass, dependency ordering, eligibility, reasoning settings, budget reservations, simulated usage, adaptation and assembly. Use scripted provider responses for reproducible offline contract and fault tests. Do not use an entirely pre-authored plan as evidence of open-ended model-based decomposition; distinguish fixture validation from actual planner quality. Actual locally permitted model execution, if used, must be explicitly labeled and measured independently. Prepare real provider trials for the future.

Compare at least the following strategies under equivalent conditions:
- Fixed strongest model.
- Fixed lowest-cost eligible model.
- Static role-to-model assignment.
- Rule-based task-aware routing.
- Rule-based routing with reactive cascading.
- Task-aware reasoning effort allocation where supported.
- Learned routing only after sufficient data.
- Deterministic execution when possible.

Measure end-to-end acceptance, task quality, verified factual accuracy, cost/resource per successful objective, total usage including failed work, p50/p95 latency, critical path, planner and evaluator overhead, retry/escalation frequency, false pass/fail rates, robustness and recovery behavior.

Use separate development and held-out datasets, versioned prompts, model/settings and policy snapshots, acceptance rubrics, source snapshots, repeated runs and uncertainty reporting. Perform ablations to discover which components add measurable value. Avoid circular validation where the same evaluator tunes and judges the system without independent checks. Report negative and inconclusive results; never require a predetermined winner.

In this foundation stage, distinguish locally measured deterministic outcomes, scripted fixture outcomes, simulated cost/latency, actual permitted local inference, and future live integration benchmarks. Never present planned or synthetic results as measured hosted model performance.

## 12. Implementation roadmap — offline/local engineering milestones

Proceed incrementally with local acceptance gates. Complete artifacts rather than architecture-only reports. Review earlier work, retain reusable source and avoid rebuilding working modules.

### G0 — Research, source reconciliation and first-principles design

Inventory requirements, existing implementation, prior architecture and ADRs. Distinguish completed, partial, mocked, missing and untested code at file/function level. Derive generic architecture, contracts, threat model and minimal implementation. Produce a gap analysis, dependency-aware backlog, roadmap, decision log and traceability matrix. Separate portable components from deferred target-specific work.

**Gate:** Current evidence, architectural responsibilities, intended scope, interfaces and dependencies reconciled; no unexamined provider dependencies in the proposed core.

### G1 — Minimal executable intelligence allocation core

Implement typed goal/task/plan/resource contracts, planner interface, capability/model registries, transparent selection rules, deterministic executor, provider port, local reference or test adapters, validation and structured trace. Start with a small sequential run. Do not assume a multi-agent framework is required.

**Gate:** A reproducible local run passes schema, eligibility, deterministic bypass, model/effort selection, invocation contract, failure and budget tests. Distinguish what was actual versus simulated.

### G2 — Portable orchestration and persistent artifacts

Implement graph validation, dependency-aware readiness, bounded parallelism, portable worker interfaces, transactional metadata, conditional claims, durable budget ledger, artifact storage and context handoff. Design local execution and future distributed ports. Persist enough data for restart and replay.

**Gate:** Independently verifiable concurrency, invalid DAG, duplicate claim, stale completion, budget race, interrupted execution and artifact provenance tests pass locally.

### G3 — Adaptive model execution and quality gates

Implement bounded provider/tool invocation, configuration-driven model/effort compatibility, context selection, deterministic validators, optional semantic evaluation contract, failure diagnosis, retries, cascading, replanning, cancellation and safe termination. Demonstrate recoveries based on actual failure cause and defined policy.

**Gate:** Locally verifiable behavior for missing context, unsupported resources, low-quality output, transient failure, security denial, cost exhaustion, stale results and replan invalidation. No unbounded execution.

### G4 — General-purpose deliverable assembly and user contract

Implement extensible capability registration, goal API/CLI, status/result/cancellation, assembly contracts, deterministic composition, optional routed synthesis and final objective-level validation. Execute task-neutral heterogeneous goals with the same engine. Do not hardcode a domain.

**Gate:** Accepted integrated output, auditable task/model/effort decisions, actual task graph and successful/failed paths; unseen combinations of registered capabilities require no changes to core logic.

### G5 — Benchmark and empirical optimization package

Implement test datasets, holdout protocol, baseline policies, experiment runner, evaluation rubrics, metrics, result schema, local evaluation and cost/resource approximation. Prepare real-model experiments for authorized resources. Add learned policy only when data supports it.

**Gate:** Reproducible offline baselines and honest measurement/uncertainty reports; future experiments defined with fair comparison and explicit bounds.

### G6 — Complete neutral foundation and release candidate

Complete source, config schemas, dependency locks, portable packaging/run commands, tests, diagrams, versioned ADRs, security controls, observability, backup/recovery, release and operator/developer guides. Add adapter conformance tests, platform requirements catalog, compatibility and risk matrix, future integration/acceptance procedure, and readiness/residual-rework assessment.

**Gate:** No known missing mandatory core logic; local release reproducible, contracts traceable, tests and limitations documented; candidate archived or versioned; provider-specific dependencies and operations not required. Stop before any target-specific implementation or external deployment.

Do not allow a deferred hosted-provider test to block independently authorable core artifacts. Do not silently mark a failed local gate as passed.

## 13. Future platform specialization — separate decision stage

Only after the neutral core is reviewed and accepted, and only if the user explicitly authorizes the next stage:

1. Characterize the target environment, workload profile, operating constraints, compliance, network/identity/data boundary, availability and cost requirements.
2. Map every logical component and port to that target's available implementations.
3. Compare target-specific alternatives using documented capabilities, deployment complexity, lifecycle, pricing, interoperability, portability and failure modes.
4. Select target-specific adapters and infrastructure via ADRs; preserve core contracts and application behavior wherever possible.
5. Create the target-specific deployment architecture, infrastructure definitions, identity/security/network integration, configuration binding, packaging and deployment tests.
6. Verify provider/model/feature availability, actual service semantics and integration behavior in the approved environment.
7. Execute live acceptance, evaluation and cost/latency benchmarks only when authorized; record actual changes and measure new core rework against the frozen baseline.
8. Feed validated design defects back into the generic core only through deliberate changes, tests and superseding ADRs.

The foundation should be usable as the source architecture for any later platform mapping. Do not promise that all target environments satisfy the same availability, capability, resource or compliance semantics. Platform adaptation is distinct planned work.

## 14. Implementation artifacts and repository organization

Prefer a small readable repository. Adapt the existing structure rather than force a rewrite. Suggested hypothesis:

```text
adaptive-ai-execution-engine/
├── README.md
├── pyproject.toml
├── configs/
│   ├── capabilities.yaml
│   ├── model-registry.yaml
│   ├── routing-policy.yaml
│   └── evaluation-policy.yaml
├── src/aaee/
│   ├── core/          # Goal, Task, Plan, Artifact, Strategy, contracts
│   ├── planning/      # interpretation, decomposition, DAG validation
│   ├── routing/       # task classification, eligibility, policy, cascade
│   ├── execution/     # scheduler, controller, budget, recovery
│   ├── capabilities/  # capability and worker registry
│   ├── context/       # scoped context and retrieval abstractions
│   ├── evaluation/    # task and objective validation
│   ├── assembly/      # integration, composition and final acceptance
│   ├── ports/         # external behavioral contracts
│   ├── adapters/      # local/reference implementations and test doubles
│   ├── security/      # policy decisions and enforcement
│   ├── telemetry/     # portable structured observability
│   └── api/           # CLI and stable user/automation interface
├── experiments/
│   ├── datasets/
│   ├── baselines/
│   ├── runner/
│   └── results/
├── tests/
│   ├── unit/
│   ├── contracts/
│   ├── integration-local/
│   ├── end-to-end/
│   └── security/
├── packaging/         # portable local build, run and release artifacts
├── ops/               # environment-neutral operational playbooks
└── docs/
    ├── research/
    ├── architecture/
    ├── adr/
    ├── traceability/
    └── implementation/
```

Remove or consolidate unnecessary modules. Port interfaces must not be speculative abstractions disconnected from a real implementation. Document when an interface should remain an ordinary function or class.

Required deliverables:

| Group | Artifacts |
|---|---|
| Research and requirements | Problem analysis, glossary, evidence catalog, requirements, comparison of architectural patterns and falsifiable hypotheses |
| Architecture | Conceptual/logical/component/data/runtime/deployment-neutral/state/sequence diagrams; boundary model; interfaces and data schemas |
| Decisions | 4W + 1H ADRs with context, options, what/why/where/when/how, trade-offs, consequences, acceptance/revisit criteria and statuses |
| Core implementation | Complete runnable domain logic, planner, scheduler, registries, router, adaptive controller, budgets, context, security, evaluation and assembler |
| Reference runtime | Local adapters with real deterministic behavior, durable local metadata/artifacts, inference/tool ports and permitted reference or fixture provider, stable API/CLI |
| Configuration and packaging | Versioned schemas, validated examples, pinned dependencies/locks, local build/run commands, portable packaging where justified |
| Validation | Unit, contract, integration-local, E2E, fault, security, concurrency, recovery and adapter conformance tests; actual local results and traces |
| Experiments | Datasets, benchmark runner, policies, cost/resource assumptions, rubrics, raw local results, future real-model test procedures |
| Operational artifacts | Threat model, policy/permission matrices, logging/metrics, failure handling, backup/restore, maintenance, rollback and operator/developer guidance |
| Governance | Gap analysis, backlog, roadmap, requirement-to-ADR-to-code-to-test traceability, risks, assumptions, versions, continuity log, frozen baseline and residual-rework assessment |
| Future target mapping | Environment requirements, port compatibility matrix, target binding template and future integration/acceptance plan; no vendor-specific resource definitions in this phase |

Keep project documentation, generated results and runtime code distinct. Provide editable diagrams using text-based representations. Supply reproducible commands and a quick-start for the local/reference engine. Avoid placeholders in mandatory domain logic. Use explicit configuration and pending integration requirements for genuine external values. Never invent an environment's credentials or endpoints.

## 15. Decision discipline, testing and definition of done

For each significant decision, create a 4W + 1H ADR:

- **What:** fundamental requirement and selected mechanism.
- **Why:** selection rationale, evidence and rejected alternatives.
- **Where:** place in the architecture and ownership boundary.
- **When:** required conditions, milestone and situations to bypass or defer it.
- **How:** concrete implementation, interface, validation and migration.

Add trade-offs, risks, acceptance tests, conditions for reconsideration, status and date. Separate an architectural hypothesis from an accepted decision supported by evidence. Document uncertainty, actual interface behavior and remaining integration work.

For each requirement distinguish: designed, authored, locally tested, statically reviewed, simulated, blocked/failed, deferred external integration. A locally passing test is not proof of actual provider quality or distributed production behavior. Report actual local test commands, output, versions, and reproduced results. Maintain a list of known mandatory gaps; resolve them before declaring the core complete. Preserve accepted tests and working behavior through changes. Do not equate the number of generated files or diagram components with engineering progress.

## 16. Autonomous project execution behavior

Work autonomously within the mandate. Decide routine technical details, model-allocation policies, architecture, test strategy and implementation order using evidence and project constraints. Do not ask me to manually select models, agents, routing policies, frameworks or subtask execution sequence for individual goals.

Maintain a coherent engineering narrative from first-principles problem definition to contracts, architecture, code, evidence and release readiness. Make assumptions explicit and challenge needless frameworks, services or abstraction. Where a choice materially affects the goal, policy, risk or irreversible external effects, surface it. If information is unavailable, parameterize safe values or record a blocker and proceed with independent work.

Do not request cloud credentials, create remote resources or use an external service to fulfill this authoring prompt. Preserve existing target-specific assets as separate historical or future implementation work. Do not switch scope from a general engine to a particular application. Do not claim multiple live LLMs have been used merely because model adapters or fixtures are present. Distinguish the AI coding assistant from the engine under development.

## 17. Success criteria

At the end of this stage, AAEE is a complete, reproducible, portable core implementation with explicit interfaces and a locally testable reference environment, such that:

- A high-level supported objective can be transformed into a valid dynamic task graph.
- The system selects capabilities and resources independently of user model choice.
- Models and supported reasoning configurations can be allocated per task/attempt, and deterministic tasks bypass inference.
- Work executes in dependency order, with bounded concurrency, approved tools, budget/admission policy and durable state.
- Intermediate results are validated, failures diagnosed and recovery decisions bounded.
- The engine assembles the requested final deliverable and verifies it against the original objective.
- New registered capabilities and adapters can be added without modifying core orchestration.
- Security and permissions are explicit and enforceable, decisions inspectable and evidence reproducible.
- Heterogeneous and unseen supported objectives are tested, and unsupported goals fail honestly.
- Core artifacts are complete, deployment-target assumptions explicit, known risks documented, and future target mapping can proceed from the frozen baseline.

The ultimate product-level quality/cost/latency advantage must be established through real controlled experiments as appropriate resources become available. This stage must not claim cloud or enterprise production acceptance, actual hosted LLM cost savings, or an achieved future 5% rework threshold.

## 18. Begin the project

Start with G0. Do not immediately select a cloud provider, generate vendor-specific infrastructure or build a huge framework.

1. Restate the problem using precise computational terminology.
2. Review the actual current repository, original requirements, prior decisions, master prompts, gaps and implementation artifacts.
3. Identify the fundamental capabilities, invariants and boundaries; distinguish portable and platform-bound work.
4. Produce a technology-neutral foundational architecture, interfaces, requirements traceability and ADRs.
5. Derive the simplest viable local reference implementation and define measurable hypotheses.
6. Produce file-level gap analysis, backlog and dependency-ordered roadmap.
7. Implement and locally validate the G1–G6 milestones progressively, completing the production-intended core code, configuration, portable packaging, tests and operational artifacts.
8. Record evidence, limitations, risks, decisions, status and outstanding external integration checks throughout.
9. Freeze the accepted generic baseline, provide the readiness/residual-change assessment and prepare the future platform-mapping plan.
10. Stop before target-specific infrastructure or live external execution until the owner explicitly authorizes that next stage.

**Do not build the engine around whichever technologies happen to exist. Build the engine around the enduring problem of allocating intelligence to work, then choose implementation technologies only when the architecture and evidence require them.**
