# CDLC and SDLC

> **Proposal v0.1.0.** This document starts as sections 5 and 8 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 5. The relationship between CDLC and SDLC

CDLC and SDLC are complementary disciplines with a continuous, two-way relationship.

![CDLC and SDLC: inputs and outputs](../diagrams/cdlc-sdlc-relationship.svg)

The SDLC produces information and discoveries that can inform changes to organizational context. CDLC provides governed context that informs activities throughout the SDLC.

### 5.1 Inputs to CDLC

Different stages of software development contribute different forms of context.

| SDLC activity | Potential CDLC inputs |
|---|---|
| Planning | Business objectives, strategic changes, investment priorities |
| Requirements | New needs, stakeholder expectations, functional and non-functional requirements |
| Architecture and design | Architectural decisions, dependencies, constraints and proposed design changes |
| Development | Implementation discoveries, capability limitations and design discrepancies |
| Testing | Conformance findings, quality observations and identified gaps |
| Deployment | Release evidence, operational readiness and approved exceptions |
| Operations and maintenance | Observed behaviour, incidents, environmental changes and architectural drift |

These inputs may initiate a Change Intention, provide evidence for an existing proposal or update the organization's understanding of its realized state.

### 5.2 Outputs from CDLC

CDLC provides governed context back to the SDLC.

Its outputs include:

- Approved business and architectural intent.
- Applicable policies, standards and constraints.
- Authoritative requirements and decisions.
- Relevant product, process, data, application and technology context.
- Contextual dependencies and impact assessments.
- Design guidance and conformance expectations.
- Approved changes and their traceability.
- Audit findings, conformance results and drift evidence.

These outputs need to be consumable by the people and systems participating in software development.

An architect may use them during design. A developer may use them during implementation. An AI agent may retrieve the applicable context before proposing or executing a change. A CI/CD pipeline may use them to evaluate conformance before a release.

The SDLC should not have to reconstruct organizational intent independently at every stage.

### 5.3 Context consumption

Context must be available in a form appropriate to its consumers.

People need to understand its meaning, rationale, authority and history.

AI agents need relevant, structured and machine-readable context, including its relationships, constraints and applicable authority.

Engineering systems need programmatic access to the context required for automated evaluation and enforcement.

The objective is not to expose every organizational record to every consumer. It is to provide the right context, with the right authority and scope, at the point where it is needed.

## 8. A continuous relationship

CDLC is not a one-time exercise performed before software development begins.

Organizational context continues to evolve throughout the life of a system.

A business decision may initiate a change to steering intent. An approved change may result in an architectural modification. An architectural change may require implementation changes. Automated audits establish evidence of realization and identify divergence.

Operational observations may expose new requirements, constraints or architectural considerations, initiating further changes.

This creates a continuous relationship:

![The CDLC continuous relationship](../diagrams/cdlc-lifecycle.svg)

**Organizational context → Governed intent → Approved changes → Architectural realization → Implementation → Conformance evidence → Evolving context**

The relationship is not necessarily linear. A change may affect multiple domains, cross several stages or require only a subset of the lifecycle.

What matters is that the changes, decisions and relationships remain governed and traceable.
