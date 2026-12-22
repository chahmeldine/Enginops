<div align="center">

# EnginOps

### Engineer the process, not just the product.

*A cross-domain philosophy of engineering and operations*

![Status](https://img.shields.io/badge/status-proposed%20manifesto-orange)
![Version](https://img.shields.io/badge/version-v0.3.0--draft-blue)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE)

[Manifesto](MANIFESTO.md) · [Principles](PRINCIPLES.md) · [Applicability](APPLICABILITY.md) · [Glossary](GLOSSARY.md) · [Roadmap](ROADMAP.md)

</div>

---

## Why EnginOps?

Professional work follows a recurring pattern: a need emerges, a change is defined, something is produced, its quality is evaluated, the result is applied, and its outcomes are observed.

These responsibilities already exist across disciplines. Yet they are often **implicit, fragmented, difficult to measure and dependent on repeated manual intervention**.

EnginOps proposes a culture in which they are made **explicit, connected, verifiable and increasingly automatable**.

> We do not seek to replace human expertise. We seek to build systems in which expertise can be expressed, reused, evaluated and improved.

## Definition

**EnginOps (Engineering + Operations)** is a philosophy of designing and operating production systems that can understand needs, orchestrate change, validate outcomes, observe their effects and continuously adapt.

The engineer is accountable not only for the deliverable, but also for **the process that produces, validates and maintains it**.

## The seven principles

| # | Principle | In short |
| :-: | --- | --- |
| 1 | **Clarity before execution** | Understand the need before choosing a solution. |
| 2 | **Explicit change over implicit expectations** | State the initial state, the desired state and the constraints. |
| 3 | **Progress without unintended regression** | Preserve what must remain valid. |
| 4 | **Repeatability and recoverability** | Make attempts reviewable, correctable and reversible where feasible. |
| 5 | **Evidence before approval** | Missing evidence is not evidence of success. |
| 6 | **Automation with accountability** | Keep responsibility, permissions and human intervention explicit. |
| 7 | **Continuous observation and adaptation** | Adapt when evidence justifies a new change. |

[Read the full principles →](PRINCIPLES.md)

## SPIRALE: the operational model

EnginOps defines the culture; SPIRALE defines its operational model, in its own framework repository.

```mermaid
flowchart LR
    T([Trigger]) --> S[Specification]
    S --> P[Prescription]
    P --> I[Iteration]
    I --> R[Review]
    R --> A[Application]
    A -- correct --> I
    A -- gather evidence --> R
    A -- approved --> L[Lookout]
    L --> E[Evolution]
    E -- new cycle --> S
```

| Value | Meaning |
| --- | --- |
| **S — Specification** | Clarify the need initiated by a Trigger. |
| **P — Prescription** | Define the initial state, intended state, constraints and protected invariants. |
| **I — Iteration** | Produce candidates through repeatable and recoverable attempts. |
| **R — Review** | Evaluate conformity to the prescription using evidence. |
| **A — Application** | Act on the Review verdict: correct, gather evidence or make the approved result effective. |
| **L — Lookout** | Observe the effective result, its outcomes and emerging signals. |
| **E — Evolution** | Qualify signals, anticipate and adapt; initiate a new cycle when justified. |

## One philosophy, many domains

| Domain | Example practices |
| --- | --- |
| Software engineering | Acceptance tests, CI/CD, application monitoring |
| Webmastering | Staging, regression testing, performance measurement, maintenance |
| Email marketing | Conversion tracking, link validation, campaign experiments |
| Branding | Audience requirements, design constraints, audience research |
| AI video production | Rights and quality checks, publication, audience analytics |
| Traffic management | Conversion instrumentation, budget constraints, controlled experiments |
| Retail operations | Service throughput, cost, preservation of required controls |

## An experimental philosophy

EnginOps is **a proposal, not a proven universal standard**. It builds on established engineering, DevOps (including CALMS), quality management and continuous improvement, and does not replace them.

Its value must be tested through documented case studies that disclose their baseline, evaluation protocol, results, limitations and failures. The philosophy remains open to revision when evidence challenges it.

## License

[CC BY 4.0](LICENSE)

---

<div align="center">

**Understand the need. Prescribe the change. Iterate. Verify. Apply. Observe. Evolve.**

</div>
