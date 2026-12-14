# Context Development Lifecycle (CDLC)

A community-developed proposal for governing organizational context and intent in agent-enabled systems.

**Status:** Proposal draft v0.2.5 · Open for industry, academic and practitioner review

> CDLC is an open proposal under development, not a finalized or ratified standard. Its concepts, terminology, classifications and implementation models are subject to discussion and revision. Contributions from the enterprise architecture, software engineering, data management, governance and AI communities are welcome.

## What CDLC is

> The **Context Development Lifecycle (CDLC)** is an emerging organizational discipline, supported by a proposed context information infrastructure, for developing, governing and maintaining organizational context throughout its lifecycle. Organizational context describes the enterprise and its intent; it is not a repository for enterprise operational records.

The **discipline** establishes the principles, practices, lifecycle activities, governance and accountability through which context is originated, acquired, structured, evaluated, approved, recorded, maintained, interpreted, disseminated and improved. The **context information infrastructure** is the proposed logical architecture and set of capabilities that support these practices. It defines logical responsibilities and capabilities, not a mandatory product, database, protocol, deployment topology or technology stack.

The full definition is in [framework/lifecycle.md](framework/lifecycle.md). Terms are defined in the [glossary](GLOSSARY.md).

## Reading order

1. [The problem domain](framework/problem-domain.md): organizational context as an enterprise asset, its boundary with operational data, and how it is classified.
2. [Definition and lifecycle](framework/lifecycle.md): the eight lifecycle stages, with their inputs and outputs.
3. [Change Intention](framework/change-intention.md): how governed context changes.
4. [Enterprise architecture and related disciplines](framework/related-disciplines.md): TOGAF, Zachman, AWS Well-Architected, ITIL, COBIT, DAMA-DMBOK, ISO standards, ADLC.
5. [CDLC and SDLC](framework/cdlc-and-sdlc.md) and [CDLC and Agile delivery](framework/agile-delivery.md).
6. [Solution architecture](framework/solution-architecture.md): capability domains and the three-plane logical architecture.
7. [Context Ledger Repositories and the three ledgers](framework/three-ledgers.md).
8. [Inference, context services and MCP](framework/inference-layer.md).
9. [Capability maturity model](framework/maturity-model.md) and [solution landscape](framework/solution-landscape.md).

## What is in this repository

| Path | Contents |
|---|---|
| [framework/](framework/) | The framework, one document per part (proposal v0.2.5) |
| [GLOSSARY.md](GLOSSARY.md) | Defined terms |
| [lineage/](lineage/) | Concept lineage rules, the lineage register and references: where CDLC reuses, adapts or maps to established frameworks |
| [discussions/](discussions/) | Open questions, proposals requiring validation, and the record of design decisions |
| [community/](community/) | Who should participate, forms of participation, working groups and community channels |
| [diagrams/](diagrams/) | Diagrams used by the framework, and those still to be drawn |
| [website/](website/) | Editorial direction and structure for ContextDevelopmentLifecycle.org |
| [MANIFESTO.md](MANIFESTO.md) | The founding manifesto, v0.1.0 |
| [GOVERNANCE.md](GOVERNANCE.md) | Stewardship, decision principles, vendor neutrality and version status |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to take part |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

## Open questions

The framework is deliberately incomplete. The questions are grouped under organizational context, lifecycle and governance, context information infrastructure, ledgers and interoperability, inference and agents, SDLC and Agile, and maturity and adoption. See [discussions/open-questions.md](discussions/open-questions.md), which also lists every proposal that requires community validation.

## Contribute to the framework

CDLC is at proposal stage, and participation is open to practitioners, researchers, vendors, professional communities and open-source projects:

- **Review the proposal.** Identify unclear definitions, missing concepts, unsupported assumptions or conflicting terminology.
- **Bring an organizational example** of how context is created, recorded, approved and maintained today.
- **Contribute research:** relevant work, models, evidence and evaluation methods.
- **Map an implementation:** how a product or open-source project supports one or more CDLC capabilities.
- **Propose a change** with an [issue](../../issues) or a [pull request](../../pulls), with rationale and supporting evidence.

Discuss concepts in [Discussions](../../discussions). See [community/participation.md](community/participation.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

Disagreement is welcome. Existing frameworks and practices should be acknowledged, credited and built upon, and new concepts introduced only where they address a clearly articulated need.

## Relationship to ContextDevelopmentLifecycle.org

[ContextDevelopmentLifecycle.org](https://contextdevelopmentlifecycle.org) explains the framework for a general audience. This repository is the canonical source and the record of framework changes and decisions. Where the two differ, this repository is authoritative, and each framework page on the website names the document and version it is drawn from.

## Governance

CDLC is under provisional, open stewardship. The initial maintainers coordinate the repository, review contributions, maintain version history and facilitate public discussion. A broader governance body has not yet been established. See [GOVERNANCE.md](GOVERNANCE.md).

## Sponsorship and support

ContextDevelopmentLifecycle.org is an open, vendor-neutral initiative. The initiative was started with support from [rkito Technologies Inc.](https://rkito.com) Support does not make CDLC a product specification or restrict independent participation and implementation. The framework is open to independent contribution and implementation.

## Licence

The written framework content, here and on ContextDevelopmentLifecycle.org, is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Any future reference implementation will be published separately under a software licence.
