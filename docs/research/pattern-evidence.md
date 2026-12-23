# G0.2 · Pattern evidence register

[Return to the pattern review](../07-ai-design-patterns.md) · 23 December 2026 · Desk research

The register maps primary papers, specifications, reference implementations and project requirements to the [catalog](../07-ai-design-patterns.md#pattern-catalog). Paper links pin the versions consulted. Review scope includes abstracts and selected paper sections, including quality estimation in S14 and limitations in S05. Source readings are static. No reproduction, local performance measurements or platform trials are claimed.

## Engineering evidence

| ID | Evidence and boundary |
| --- | --- |
| A | [Neutral mandate §§3–11](../reference/technology-neutral-master-prompt.md), [vision v0.2](../02-vision.md) and [requirements R01–R13](../05-specification.md). Normative design input, with review decisions still open. |
| B | [Building effective agents](https://www.anthropic.com/research/building-effective-agents). Practitioner taxonomy of chaining, routing, parallelism, orchestration and evaluation. The proposed AAEE controller retains execution authority even when a model suggests work. |
| C | [Python 3.13 graphlib contract](https://docs.python.org/3.13/library/graphlib.html) and [CPython v3.13.0 implementation](https://github.com/python/cpython/blob/v3.13.0/Lib/graphlib.py). TopologicalSorter.done decrements outstanding predecessor counts. Marking a node done merely because a worker returned would release invalid inputs. The caller must enforce acceptance. Reject a cyclic plan even if other nodes are ready. |
| D | [RouteLLM controller source](https://github.com/lm-sys/RouteLLM/blob/0b64fdafe049e596a3f5657c219329f24af24198/routellm/controller.py). The inspected routing path reads the last message content and passes a threshold and model pair to a router. Scope, dependencies, uncertainty and total run budget need an independent decision boundary. This is one inspected path, not a complete package audit. |
| E | [Temporal workflow execution overview](https://docs.temporal.io/workflow-execution). Illustrates durable execution semantics. A runtime choice cannot guarantee that an external action is safe to repeat. |
| F | [RFC 9110 §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2). HTTP guidance restricts automatic repeat of non-idempotent operations. AAEE extends the caution to tool contracts by design. |

B and E are evolving documentation. C and D are candidate examples, with no stack selection implied.

## Primary literature

| Source | Relevant result and transfer limit | Patterns |
| --- | --- | --- |
| [S01 · Plan-and-Solve](https://arxiv.org/abs/2305.04091v3) | Separates plan formation from solving in prompting experiments. AAEE adds an external validation boundary. | P03 |
| [S02 · Least-to-Most](https://arxiv.org/abs/2205.10625v3) | Uses answers to simpler subproblems in later steps. This does not establish that every task benefits from splitting. | P04 |
| [S03 · ADaPT](https://arxiv.org/abs/2311.05772v2) | Recursively decomposes difficult work when execution struggles. AAEE would first rule out missing authority and evidence. | P04, P25 |
| [S04 · Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657v3) | Classifies design, coordination and verification failures in annotated traces. A taxonomy alone cannot predict their frequency here. | P05, P06, P17, P22, P25 |
| [S05 · Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v3) | Reports different outcomes for decomposable and sequential workloads under controlled comparisons. The studied tasks and configurations limit transfer. | P05, P06, P22, P23 |
| [S06 · LLMCompiler](https://arxiv.org/abs/2312.04511v3) | Coordinates dependent function calls and exploits parallelism. AAEE adds accepted-input and reservation requirements before release. | P07 |
| [S07 · ReWOO](https://arxiv.org/abs/2305.18323v1) | Separates reasoning from observation processing. Symbolic output references suit known dependencies. | P08 |
| [S08 · ReAct](https://arxiv.org/abs/2210.03629v3) | Interleaves action and observation-driven reasoning. Its task results do not establish safe delegation. | P09 |
| [S09 · InjecAgent](https://arxiv.org/abs/2403.02691v3) | Evaluates indirect prompt injection via tool data. Supports treating retrieved content as untrusted. | P09, P11 |
| [S10 · Lost in the Middle](https://arxiv.org/abs/2307.03172v3) | Finds position-sensitive use of long inputs in the evaluated tasks. Request-specific recall still needs measurement. | P10, P28, P29 |
| [S11 · Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401v4) | Combines retrieval and generation on knowledge-intensive tasks. Retrieving a passage cannot establish entailment. | P11 |
| [S12 · Adaptive-RAG](https://arxiv.org/abs/2403.14403v2) | Selects retrieval strategies by question complexity. AAEE would also check authority and evidence gaps. | P11 |
| [S13 · RouteLLM](https://arxiv.org/abs/2406.18665v4) | Learns routing from preference data. User preference and goal correctness may differ. | P12, P13 |
| [S14 · A Unified Approach to Routing and Cascading for LLMs](https://arxiv.org/abs/2410.10347v6) | Examines model selection with pre- and post-inference quality estimates. Theoretical results depend on assumptions that have not been established for AAEE. | P13, P14 |
| [S15 · FrugalGPT](https://arxiv.org/abs/2305.05176v1) | Studies cascades and other cost strategies on benchmark queries. Its prices, proportions and savings are not AAEE inputs. | P14 |
| [S16 · Scaling LLM Test-Time Compute Optimally](https://arxiv.org/abs/2408.03314v1) | Investigates inference-time compute allocation by difficulty. It does not specify equivalent effort settings across providers. | P15 |
| [S17 · Tree of Thoughts](https://arxiv.org/abs/2305.10601v2) | Explores alternatives using intermediate assessments. Weak scoring can undermine the search. | P16 |
| [S18 · Self-Refine](https://arxiv.org/abs/2303.17651v2) | Reports task-specific gains from iterative self-feedback. Preference gains cannot certify a factual correction. | P18, P19 |
| [S19 · Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798v2) | Reports difficulty and possible regressions in unaided reasoning correction. This qualifies generalizations from Self-Refine. | P18, P19 |
| [S20 · Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685v4) | Studies agreement with preferences and position, verbosity and self-enhancement biases. Local calibration is still required. | P20 |
| [S21 · Self-Consistency](https://arxiv.org/abs/2203.11171v4) | Aggregates answers from diverse samples. The mechanism assumes answers can be compared meaningfully. | P21 |
| [S22 · Multiagent Debate](https://arxiv.org/abs/2305.14325v1) | Studies exchanging and revising candidate answers. Factual gains in the studied settings cannot establish authority or truth here. | P22 |
| [S23 · Mixture-of-Agents](https://arxiv.org/abs/2406.04692v1) | Uses earlier agents’ outputs as context for later layers. The additional work must be priced and checked. | P23 |
| [S24 · Reflexion](https://arxiv.org/abs/2303.11366v4) | Uses verbal feedback and episodic memory across trials. AAEE proposes a narrower, run-scoped use. | P28, P29 |
| [S25 · Doubly Robust Policy Evaluation and Learning](https://arxiv.org/abs/1103.4601v2) | Addresses evaluation under partial feedback. Unsupported actions remain a problem for inference from historical logs. | P30, P31, P32 |
| [S26 · Contextual bandits for news recommendation](https://arxiv.org/abs/1003.0146v2) | Illustrates context-dependent decisions with action feedback. The reward and workload differ from AAEE. | P31 |
| [S27 · Training language models with human feedback](https://arxiv.org/abs/2203.02155v1) | An example of learned reward and policy optimization for instruction following. It does not demonstrate that workflow routing needs reinforcement learning. | P32 |

## Why the studies suggest different choices

- **S07 and S08** vary in when a worker needs observations. If an earlier response determines which source may be read next, a fully preplanned lookup is fragile. If every reference is known, repeated deliberation may waste resources.
- **S04, S05 and S06** separate execution parallelism from adding independent decision makers. Parallel exact calculations can help even when a second model would add no information.
- **S13–S16** address separate levers. Choosing a resource in advance, trying another after evaluation and allocating more computation to one resource have different information, latency and cost requirements.
- **S18–S20** use different tasks and evaluation signals. A better draft can still contain a false assertion. Keep verification independent of the revision decision.
- **S25–S27** distinguish one-step rewards, historical policy evaluation and learning over sequences. None licenses experimentation on active user work.

A later evidence update should record the version reviewed, exact claim affected, new comparison group and whether a recommendation changes. Retain negative findings. Review the full methodology and implementation of any candidate before making it a dependency.
