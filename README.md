# Neutral Adaptive AI Execution Engine (AAEE)

AAEE is a general-purpose adaptive AI execution engine. It decomposes a user objective into subtasks where useful, plans their execution, selects an appropriate model and reasoning effort for each inference task, verifies results and renders the requested deliverable. It chooses when ordinary computation is sufficient, when inference is justified and how to correct failures within the user's authority, quality requirements and budget.

**Current stage · G0.2 · Review B · AI design patterns (draft v0.1) · 23 December 2026**

This repository's `main` branch is the source of truth for the neutral design. All twelve architecture decisions are proposed. The roadmap awaits joint review. Implementation, tests, live inference and deployment remain on hold.

## Visual guide

![From user objective to verified output](docs/diagrams/01-engine.svg)

[Product vision mind map](docs/diagrams/04-product-vision.svg) · [Execution overview](docs/diagrams/01-engine.svg) · [Intelligence allocation](docs/diagrams/02-allocate.svg) · [Design review loop](docs/diagrams/03-review.svg) · [Detailed architecture diagrams](docs/04-architecture.md)

## Start here

Start with the [pattern review](docs/07-ai-design-patterns.md) and the [D4 decision diagram](docs/diagrams/09-patterns-diagnosis.svg). When a result fails a check, what evidence would justify spending more on inference?

The review includes [32 patterns](docs/07-ai-design-patterns.md#pattern-catalog), [five worked scenarios](docs/07-ai-design-patterns.md#five-paper-walkthroughs) and a [research evidence register](docs/research/pattern-evidence.md). The earlier [success and autonomy proposals](docs/02-vision.md#decisions-for-this-review) remain open.

| Document | Review question |
| --- | --- |
| [01 · Design options](docs/01-design-options.md) | Which AI patterns and software choices solve a demonstrated need? |
| [02 · Product vision](docs/02-vision.md) | What qualifies as success, and where does autonomy end? |
| [03 · Architecture decision records](docs/03-adrs.md) | Which proposals should we accept, revise or defer? |
| [04 · Architecture](docs/04-architecture.md) | Who controls the plan, budget, execution and acceptance? |
| [05 · Behavioral specification](docs/05-specification.md) | What must stay true during failures, retries and cancellation? |
| [06 · Review roadmap and decision log](docs/06-review-roadmap.md) | What remains open and which decisions depend on one another? |
| [07 · AI design patterns](docs/07-ai-design-patterns.md) | Which patterns are core, conditional or deferred, and why? |

## How decisions become authoritative

- The [technology-neutral master prompt v1.0](docs/reference/technology-neutral-master-prompt.md) preserves the original scope and long-term objectives. The current design-only instruction takes precedence over its directions to implement or run anything.
- Record agreed decisions and unresolved questions in the [review log](docs/06-review-roadmap.md). Update the relevant ADR, design and requirement together. A document appearing on `main` does not imply approval.
- Use stable file paths and Git history for revisions. Refer to a commit when discussing an earlier version. Previous chat attachments and saved drafts are historical copies.
- Keep vendor-specific material and unrelated conversation history outside this neutral design. Earlier documents mentioned in the comparison provide historical context only.
- Roadmap agreement and permission to begin implementation are separate decisions.
