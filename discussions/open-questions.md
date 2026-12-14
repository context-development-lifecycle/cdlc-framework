# Open questions

> **Proposal draft v0.2.5 — subject to change.** Sections 15 and 21 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 15. Open questions

The framework is deliberately incomplete. The live page should link to actual GitHub discussions and reflect their current status.

### Organizational context

- What should be included in the formal scope of organizational context?
- Which classification dimensions are essential, and which should remain optional?
- What criteria distinguish governed organizational context from operational records and analytical data?
- Which source-system references, schemas, API contracts and access metadata should be governed as context?
- What controls should apply when a contextualized query combines approved context with operational data retrieved at runtime?

### Lifecycle and governance

- What are the minimum lifecycle states required for governed context?
- Which classes of context change require a Change Intention?
- How should emergency changes, temporary exceptions and delegated authority work?
- How should context be retired, superseded or retained?

### Context information infrastructure

- What logical components and responsibilities are required to support the CDLC discipline?
- Which capabilities must be common infrastructure, and which may be delegated to existing enterprise systems?
- How should the logical architecture preserve authority and lifecycle semantics across distributed repositories and services?
- What interoperability contracts are needed between repositories, inference, retrieval, governance and assurance capabilities?

### Ledgers and interoperability

- What are the minimum record types and metadata required in each CLR?
- What should be common across the three ledgers?
- How should records link to source systems without duplicating their authority?
- Which interfaces and exchange formats should be standardized?

### Inference and agents

- What evidence must an inference result provide?
- How should the system represent uncertainty and conflicting context?
- How should agents establish identity, scope and authorization?
- What should be exposed through MCP, APIs or other interfaces?

### SDLC and Agile

- What is the minimum context linkage required for a backlog item or engineering change?
- How should a team determine whether a change requires a CHI?
- How should automated conformance checks relate to human review?

### Maturity and adoption

- What evidence distinguishes one maturity level from another?
- Should assessment profiles differ by sector or organizational size?
- How should the maturity model be validated?
- What competencies should a CDLC practitioner demonstrate?

## Discussion threads

The three questions published with v0.1.0 each have a thread, and remain open under the groups above:

| Thread | Question | Group in v0.2.5 |
|---|---|---|
| [#1 Context ontology](https://github.com/context-development-lifecycle/cdlc-framework/discussions/1) | Are Business, Data, Application and Technology the right top-level domains? | Organizational context |
| [#2 Intent model](https://github.com/context-development-lifecycle/cdlc-framework/discussions/2) | Are Does, Should, Can and Wants sufficient? | Organizational context |
| [#3 Lifecycle architecture](https://github.com/context-development-lifecycle/cdlc-framework/discussions/3) | Are Change Intentions, separate CLRs and an inference layer the right mechanisms? | Lifecycle and governance; Ledgers and interoperability |

The other questions above do not have threads yet.

## 21. Proposals requiring community validation

The following are proposals, not settled specifications:

- The formal definition and scope of organizational context, including the boundary with operational data, analytical data and contextual references/access metadata.
- The four-domain context classification and its cross-cutting concerns.
- The What, How, Where, Who, When and Why descriptive dimensions.
- The Does, Should, Can and Wants state distinctions.
- The eight-stage CDLC lifecycle.
- The Change Intention states, thresholds and approval rules.
- The three-CLR model and minimum record requirements.
- The logical architecture and capability boundaries of the proposed context information infrastructure.
- The responsibilities and boundaries of the inference layer.
- The role of MCP and other interoperability interfaces.
- The CDLC capability taxonomy.
- The five-level maturity model and assessment evidence.
- The concept lineage register, attribution rules and mapping relationship types.
- The detailed crosswalks to TOGAF, the Zachman Framework, the AWS Well-Architected Framework, ITIL, COBIT, DAMA-DMBOK, ISO management-system standards and other professional bodies, including edition-specific mappings and explicit non-equivalences.
- The governance model and criteria for a future ratified version.

The website should invite informed review of these proposals and maintain a visible record of their evolution.
