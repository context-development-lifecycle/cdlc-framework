# Context Development Lifecycle (CDLC)

A community-developed proposal for governing organizational context and intent in agent-enabled systems.

**Status:** Proposal v0.1.0 · Open for discussion and collaboration

> CDLC is an open proposal under development. Its concepts, terminology, classifications and implementation models are subject to discussion and revision. Contributions from the enterprise architecture, software engineering and AI communities are welcome.

## What CDLC is

> The Context Development Lifecycle (CDLC) is the discipline through which an organization governs the origination, evolution, recording and dissemination of its organizational context and intent. It establishes how context expressed by people and agents is identified, classified, proposed, evaluated, approved, recorded and maintained as an authoritative, machine-readable body of organizational knowledge. It enables that governed context to be interpreted and consumed by people, systems and autonomous agents across the enterprise.
>
> Changes to governed context are managed through Change Intentions, with approval of organizational intent remaining an accountable human decision. Context is maintained in governed, versioned Context Ledger Repositories (CLRs), with an inference layer enabling its discovery, interpretation, impact assessment and dissemination.

Start with the [manifesto](MANIFESTO.md).

## Open questions for v0.1.0

The proposal is published with three questions deliberately left open. They are where contributions matter most.

1. **Context ontology.** Are Business, Data, Application and Technology the right top-level domains? Are additional or different classifications needed?
2. **Intent model.** Are Does, Should, Can and Wants sufficient to describe the different states and expressions of organizational context?
3. **Lifecycle architecture.** Are Change Intentions, separate Context Ledger Repositories and an inference layer the right mechanisms for governing and delivering context across the SDLC?

Each has its own thread in [Discussions](../../discussions). The background is in [discussions/open-questions.md](discussions/open-questions.md).

## What is in this repository

| Path | Contents |
|---|---|
| [MANIFESTO.md](MANIFESTO.md) | The CDLC manifesto, v0.1.0 |
| [framework/](framework/) | One document per part of the framework, developed in detail from the manifesto |
| [discussions/](discussions/) | Open questions and the record of design decisions |
| [diagrams/](diagrams/) | Diagrams used by the framework documents |
| [GOVERNANCE.md](GOVERNANCE.md) | How decisions are made and how versions are numbered |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to take part |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

## Contribute to the framework

CDLC is developed in the open, and anyone can take part:

- **Explore the framework.** Start with the [manifesto](MANIFESTO.md), then the [framework documents](framework/).
- **Participate in open discussions** in [Discussions](../../discussions).
- **Identify gaps and challenge assumptions,** beginning with the three open questions above.
- **Propose improvements** through [Issues](../../issues).
- **Contribute to the development of CDLC** with a [pull request](../../pulls).

The [contribution guide](CONTRIBUTING.md) explains how.

| Where | For |
|---|---|
| [Discussions](../../discussions) | Debating concepts, asking questions, exchanging ideas |
| [Issues](../../issues) | Identifying gaps, proposing changes, tracking open questions |
| [Pull requests](../../pulls) | Submitting improvements to the manifesto and the framework |
| [Releases](../../releases) | Versioned milestones of the proposal |

Disagreement is welcome. Existing frameworks and practices should be acknowledged, examined and built upon, and new concepts introduced only where they address a clearly articulated need. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Relationship to ContextDevelopmentLifecycle.org

[ContextDevelopmentLifecycle.org](https://contextdevelopmentlifecycle.org) explains the framework for a general audience: its concepts, examples and adoption. This repository is the canonical source. Where the two differ, this repository is authoritative, and each page on the website names the document and version it is drawn from.

## Governance

CDLC is a proposal draft, not a finalized or ratified standard. It is developed under a provisional, open stewardship model: an initial group of maintainers oversees the repository, anyone can participate, and material decisions are documented with their rationale. A broader governance body is expected to emerge through community participation; none exists yet. See [GOVERNANCE.md](GOVERNANCE.md).

## Relationship with rkito

CDLC was initiated with support from [rkito Technologies Inc.](https://rkito.com) rkito supports the discipline and implements it through vertically integrated infrastructure. CDLC itself is vendor-neutral and remains open to independent participation, interpretation and implementation: it does not depend on any product, and no single vendor is the authority on it.

## Licence

The written framework content, here and on ContextDevelopmentLifecycle.org, is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Any future reference implementation will be published separately under a software licence.
