# The EnginOps Manifesto

**Engineer the process, not just the product.**

> Status: Proposed manifesto · v0.3.0-draft
> Scope: Cross-domain engineering and operations

## Why EnginOps?

Professional work follows a recurring pattern: a need emerges, a change is defined, something is produced, its quality is evaluated, the result is applied, and its outcomes are observed.

These responsibilities already exist across disciplines. Yet they are often implicit, fragmented, difficult to measure and dependent on repeated manual intervention.

EnginOps proposes a culture in which these responsibilities are made explicit, connected, verifiable and increasingly automatable.

We do not seek to replace human expertise. We seek to build systems in which expertise can be expressed, reused, evaluated and improved.

## Definition

**EnginOps (Engineering + Operations)** is a philosophy of designing and operating production systems that can understand needs, orchestrate change, validate outcomes, observe their effects and continuously adapt.

A production system may produce software, services, designs, campaigns, audiovisual content, research or other deliverables. Its tools and practices depend on the domain.

The engineer is accountable not only for the deliverable, but also for the process that produces, validates and maintains it.

## Fundamental principles

### 1. Clarity before execution

Understand the need before choosing a solution. A request, creative ambition, question, opportunity, optimization or incident can initiate engineering work.

### 2. Explicit change over implicit expectations

Establish the initial state, the desired state and the constraints that govern the transition. Make expected outcomes and acceptance criteria explicit.

### 3. Progress without unintended regression

Preserve the capabilities, business rules and safeguards that must remain valid. A change is not an improvement simply because one indicator increases.

### 4. Repeatability and recoverability

Design production processes so that attempts can be reviewed, corrected, repeated or reversed where feasible. Anticipate failure and make irreversible actions explicit.

### 5. Evidence before approval

Evaluate results against declared criteria. Use tests, observations, measurements, research, human evaluation or other appropriate evidence. Missing evidence is not evidence of success.

### 6. Automation with accountability

Formalize recurring operations and automate them when doing so is useful, reliable enough for their intended risk, and appropriately authorized. Use people, software, services and AI according to their capabilities. Keep responsibility, permissions and human intervention explicit.

The ambition is not automation at all costs; it is to make the process progressively more controllable, measurable and automatable.

### 7. Continuous observation and adaptation

Observe the effective product, service, outcomes and relevant environment. Qualify new signals, anticipate failure, and adapt when evidence justifies a new change.

## SPIRALE — The seven operational values

SPIRALE translates the philosophy into an operational cycle:

| Value | Meaning |
| --- | --- |
| **S — Specification** | Clarify the need initiated by a Trigger. |
| **P — Prescription** | Define the initial state, intended state, constraints and protected invariants. |
| **I — Iteration** | Produce candidates through repeatable and recoverable attempts. |
| **R — Review** | Evaluate conformity to the prescription using evidence. |
| **A — Application** | Act on the Review verdict: correct, gather evidence or make the approved result effective. |
| **L — Lookout** | Observe the effective result, its outcomes and emerging signals. |
| **E — Evolution** | Qualify signals, anticipate and adapt; initiate a new cycle when justified. |

SPIRALE has its own framework repository. EnginOps defines the culture; SPIRALE defines its operational model.

## Technology and domain agnosticism

EnginOps is not tied to a programming language, a cloud provider, an AI model, a specific platform or a single profession.

For example, the same principles can be explored in:

- **Software engineering:** acceptance tests, CI/CD and application monitoring.
- **Webmastering:** staging, regression testing, performance measurement and maintenance.
- **Email marketing:** conversion tracking, link validation and campaign experiments.
- **Branding:** explicit audience requirements, design constraints and audience research.
- **AI video production:** rights and quality checks, publication and audience analytics.
- **Traffic management:** conversion instrumentation, budget constraints and controlled experiments.
- **Retail operations:** service throughput, cost and preservation of required controls.

Each domain requires its own vocabulary, tools, evidence methods and safeguards.

## Relationship to existing practices

EnginOps is inspired by established engineering, DevOps (including the CALMS values), quality management and continuous improvement. It does not claim to have invented iteration, feedback, automation, measurement or operational monitoring.

The proposal is to bring these practices together in a cross-domain operating philosophy with a shared vocabulary, explicit state transitions, evidence-driven decisions and continuous adaptation.

EnginOps does not replace these existing practices. It seeks to make their relevant mechanisms transferable across domains.

## An experimental philosophy

EnginOps is a proposal, not a proven universal standard.

Its applicability and value must be tested through documented case studies. Relevant measures may include cycle time, cost, quality, regression rate, recovery time, manual effort and user outcomes.

Experiments should disclose their baseline, evaluation protocol, results, limitations and failures. A simulation demonstrates a mechanism; it does not demonstrate real-world effectiveness.

The philosophy itself must remain open to revision when evidence challenges it.

## Project structure

- **EnginOps:** this manifesto, principles and philosophy.
- **SPIRALE:** the operational framework, templates, tool catalogue and case studies.

The two projects are intentionally independent but complementary.

---

**Understand the need. Prescribe the change. Iterate. Verify. Apply. Observe. Evolve.**
