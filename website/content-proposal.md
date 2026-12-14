# Website content and information architecture

> **Proposal draft v0.2.5 — subject to change.** Editorial direction, section 1 (Home), section 18 (Site navigation) and section 19 (Website implementation notes) of the CDLC website content and information architecture proposal, version 0.2.5 (14 December 2026). The framework sections of that proposal are kept in [framework/](../framework/); this file keeps the parts that are about the website. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

**Version:** 0.2.5  
**Status:** Proposal draft — open for industry, academic and practitioner review  
**Date:** 14 December 2026  
**Content licence:** CC BY 4.0

## Editorial direction

This site presents CDLC as an emerging enterprise discipline. It is not a product website, vendor directory or community recruitment campaign. Its purpose is to define the problem, explain the discipline and its lifecycle, establish its relationship with adjacent practices, describe the solution architecture, and provide a credible basis for collaboration.

The site must distinguish established concepts, proposed CDLC concepts, open questions and decisions accepted by the community. It must not present draft concepts as a ratified standard.

Where CDLC reuses, adapts or aligns with concepts from established frameworks, standards or bodies of practice, the source must be identified and credited at the point of use and in a maintained concept lineage register. The documentation must state what is being reused, how it is used in CDLC, whether its meaning has been adapted, and where the CDLC treatment differs. A generic bibliography is not sufficient. This attribution and mapping discipline is a foundation for interoperability and synergy with existing enterprise practices.

Use formal, direct language. Avoid promotional slogans and generic appeals to innovation. Define terms before abbreviating them. Distinguish context origination from the systems in which context is recorded; proposed intent from approved intent; and approved intent from observed implementation. Do not imply that every software change is a Change Intention or that agents approve organizational intent.

## 1. Home

### Hero

**Eyebrow:** Context Development Lifecycle · Version 0.2.5 · Proposal Draft

**Headline:** Organizational context is an enterprise asset. It requires an enterprise discipline.

An organization operates according to a body of intent and knowledge: its objectives, policies, capabilities, processes, architecture, decisions, responsibilities, constraints and relationships. This context is created and changed by people and, increasingly, by agents. It is recorded across documents, models, repositories, applications and conversations, but is rarely governed as one connected and continuously maintained enterprise asset.

The Context Development Lifecycle (CDLC) proposes an organizational discipline and a supporting context information infrastructure for originating, structuring, governing, maintaining, interpreting and distributing organizational context. The discipline defines how context evolves; the infrastructure provides the logical architecture and technical capabilities needed to preserve its authority, relationships and provenance, and make it usable by people, systems and agents.

**Actions:** Read the framework · Examine the open questions · Participate in the work

### The problem

Organizations have established disciplines for managing transactions, data, software, architecture, risk and operational change. They also hold extensive knowledge about how the organization is intended to operate. That knowledge is distributed across people, processes, systems and organizational artifacts. Its authority, completeness, currency and applicability are often difficult to establish.

The issue is not simply that information is distributed. The issue is the absence of a consistent lifecycle for governing the context represented by that information and the relationships between its parts.

Historically, this context has been developed primarily for human consumption. It is assembled through collaboration between domain experts, business stakeholders, architects, engineers and other subject matter specialists. The process is iterative: information is discovered, discussed, challenged, validated, reconciled and refined before it is considered sufficiently complete and reliable for use.

The resulting context is rarely complete in an absolute sense. It reflects the knowledge available at a particular point in time, the scope of the exercise and the decisions reached by the people involved. It is captured in documents, models, policies, architecture decisions, requirements, tickets and other organizational artifacts. As work progresses through the Software Development Lifecycle (SDLC), context is interpreted and transferred between teams. That transfer often depends on meetings, design reviews, workshops, handovers and ongoing conversations through which people communicate rationale and implicit knowledge that the artifacts do not fully capture.

This approach has evolved around human collaboration and human-paced change. It is expensive to maintain, difficult to synchronize across organizational boundaries and susceptible to becoming outdated as the organization and its technology evolve.

The introduction of non-human intelligence changes the conditions under which context is produced and consumed. AI agents can retrieve information across a wider scope and at a greater speed than conventional human workflows. They do not necessarily participate in the collaborative processes through which people establish shared understanding, challenge assumptions and reconcile conflicting information. They can retrieve information without establishing whether it is authoritative, current or applicable. They can also generate large volumes of information, including duplicated, excessive, incomplete or incorrect material.

The result is a growing gap between the rate at which information is accessed and produced, and the organization's ability to validate, govern and maintain the context that gives it meaning. Decisions and representations that were previously adequate for human-paced workflows can become stale much sooner when consumed by systems operating continuously and at machine speed.

This is not simply a problem of making existing documents searchable or providing agents with a larger knowledge base. It requires a different treatment of enterprise context.

### What CDLC proposes

CDLC establishes the discipline for developing and governing an abstraction of relevant enterprise information as organizational context. This abstraction is not a replication of all enterprise data or a repository of customer and transactional records. It is a materialized representation of information relevant to understanding how the organization operates, what it intends, what it permits and expects, and how its parts relate.

People and agents originate context. Existing systems and organizational artifacts are places where context may be recorded, not originators of organizational intent. CDLC may acquire context-bearing artifacts and context-related metadata from those sources, preserving provenance and source authority. It does not ingest customer, account, payment, order or other operational business records into its governed context repositories. Operational data may be accessed separately through the authoritative source systems when a task requires it, and may provide evidence that organizational context should be reviewed.

The resulting context must be identifiable, machine-readable, queryable, resolvable and traceable. Its elements and relationships must be discoverable, and their authority, provenance, lifecycle state and applicability must be determinable. CDLC defines how context is originated, acquired, classified, evaluated, approved, recorded, maintained, interpreted and disseminated to authorized human and machine consumers.

CDLC also proposes a supporting **context information infrastructure**: a logical architecture and set of capabilities through which the discipline can be put into practice. This includes capabilities for context modelling, governed repositories, lifecycle and authority management, relationship and inference services, context retrieval and delivery, interoperability, and assurance. The infrastructure is intended to support the discipline across enterprise domains; it is not a prescription for a single product, database, deployment topology or technology stack.

### Core concepts

**Organizational context:** The connected body of information that describes and informs an organization's identity, objectives, operating model, capabilities, decisions, architecture, constraints, responsibilities and intended behaviour.

**Context Development Lifecycle:** The lifecycle through which organizational context is originated, acquired, structured, evaluated, governed, maintained, interpreted, disseminated and improved.

**Context Ledger Repositories (CLRs):** Governed repositories that preserve authoritative records, state, relationships, history and provenance of organizational context. The proposed model separates Steering, Architecture and Code ledgers.

**Context information infrastructure:** The proposed logical architecture and supporting capabilities through which organizational context is modelled, governed, preserved, interpreted and made available to authorized consumers. It supports the CDLC discipline but does not prescribe a single product or technology stack.

**Inference layer:** Capabilities that interpret relationships across governed context, identify relevant information, evaluate dependencies and impacts, and assemble context for a particular purpose. It does not replace the authoritative record.

**Change Intention (CHI):** A formal proposal to change governed organizational context. It is evaluated against the applicable approved baseline and affected context. Approval of organizational intent remains an accountable human decision.

### Work under development

1. Organizational context and intent
2. CDLC lifecycle and governance
3. Relationship with enterprise architecture, SDLC and Agile delivery
4. Context Ledger Repository model and interoperability
5. Inference, context services and agent interfaces
6. Capability framework, maturity assessment and adoption
7. Context information infrastructure, solution landscape and implementation patterns

## 18. Site navigation

### Primary navigation

- The problem
- The framework
- Lifecycle
- Enterprise architecture
- SDLC and Agile
- Solution architecture
- Maturity model
- Get involved

### Supporting pages

- Working groups
- Open questions
- Community
- Governance
- Glossary
- Updates
- Code of conduct
- About and support

### Footer support disclosure

"ContextDevelopmentLifecycle.org is an open, vendor-neutral initiative. The initiative was started with support from rkito Technologies Inc. The framework is open to independent contribution and implementation."

## 19. Website implementation notes

1. Every framework page should identify the source document and version in the canonical repository.
2. Every draft page should carry a visible "Proposal draft — subject to change" notice.
3. Open questions and proposal status should be sourced from GitHub rather than maintained as unlinked static claims.
4. Do not publish contributor counts, organizational logos, working-group leads, meeting dates or endorsements until verified and approved for publication.
5. Keep framework content readable without requiring a GitHub account. Link to GitHub for discussion and contribution.
6. Use diagrams to explain relationships, not as substitutes for definitions.
7. Distinguish normative framework statements from examples, implementation options and unresolved proposals.
8. Do not list vendors as endorsed, certified or conformant unless a future assessment process explicitly supports such a claim.
9. Label the maturity model as proposed until assessment criteria have been tested.
10. Include open-source projects and commercial products on equal terms in the solution taxonomy.
11. Present MCP as an interoperability mechanism, not as the CDLC architecture itself.
12. Show the three CLRs as distinct logical repositories connected through shared identity, relationships and inference.
13. Keep the site independent of rkito product messaging. Describe rkito's support transparently in the About or Governance section.
14. Use the GitHub repository as the canonical record for framework changes and decisions.
