# The CDLC framework: definition and lifecycle

> **Proposal draft v0.2.5 — subject to change.** Sections 3.1 to 3.3 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 3.1 Definition

The **Context Development Lifecycle (CDLC)** is an emerging organizational discipline, supported by a proposed context information infrastructure, for developing, governing and maintaining organizational context throughout its lifecycle. Organizational context describes the enterprise and its intent; it is not a repository for enterprise operational records.

The **discipline** establishes the principles, practices, lifecycle activities, governance and accountability through which context is originated, acquired, structured, evaluated, approved, recorded, maintained, interpreted, disseminated and improved. It establishes how information about organizational identity, objectives, capabilities, processes, architecture, decisions, responsibilities and constraints is represented as a connected contextual abstraction; how its provenance, authority, applicability and lifecycle state are determined; and how changes are evaluated and approved.

The **context information infrastructure** is the proposed logical architecture and set of capabilities that support these practices. It provides the means to model and relate context, preserve governed records and their history, manage authority and lifecycle state, interpret relationships, resolve and deliver relevant context, and assure its quality and use.

CDLC may acquire context-bearing information and references from organizational systems, and may use operational evidence to identify context that requires review. It does not ingest operational business records into CLRs or assume the authority of the systems that maintain them. Where a task requires such records, they are retrieved through the authoritative source systems under their access controls. The CDLC infrastructure model defines logical responsibilities and capabilities, not a mandatory product, database, protocol, deployment topology or technology stack.

CDLC applies across organizational domains and lifecycle activities. It is not limited to software engineering or to the context consumed by AI agents.

## 3.2 Lifecycle stages

The stages describe the lifecycle of organizational context. They are not mandatory sequential project phases. They can operate continuously, in parallel and at different speeds for different context items.

### 1. Identify and scope

Determine which organizational context needs to be represented or governed, why it matters, which domains it affects, who has an interest in it and what authority is relevant.

**Inputs:** Strategy, business change, regulatory obligations, architecture work, operational findings, stakeholder concerns, engineering discoveries and existing records.

**Outputs:** Scoped context subject, accountable owner or steward, affected domains, source references and governance requirements.

### 2. Originate and acquire

Context is expressed, discovered or proposed by people and agents. It may be authored directly or acquired from existing organizational artifacts and systems. Acquisition is limited to context-bearing information and relevant metadata or references; it does not mean ingesting operational customer, account, transaction or other business records. Acquisition must preserve provenance and must not silently convert an unverified source into approved intent.

**Inputs:** Human knowledge, agent-generated proposals, policies, decisions, models, requirements, tickets, architecture records, context-related metadata and references to operational evidence.

**Outputs:** Candidate context records, source references, provenance, authorship and initial status.

### 3. Classify and structure

Represent candidate context in a form that supports identification, relationships, interpretation and governance. Classify it by domain, subject, perspective, lifecycle state, authority and applicability.

**Inputs:** Candidate context and provenance.

**Outputs:** Structured records, classifications, relationships, ownership assignments, applicability and validation findings.

### 4. Evaluate and reconcile

Assess context for completeness, consistency, duplication, conflict, relevance, authority and impact. Compare proposals with the current approved baseline and identify affected context. Determine whether a change is required and what review or approval is appropriate.

**Inputs:** Structured context, applicable baselines, policies, dependencies, evidence and stakeholder input.

**Outputs:** Evaluation results, conflict and impact findings, proposed resolutions and, where a change to governed context is proposed, a Change Intention.

### 5. Approve and establish authority

Apply the organization's accountability and decision rights. An agent may prepare a proposal, perform checks and provide analysis, but approval of organizational intent remains with an accountable person or authorized governance body.

**Inputs:** Change Intention, supporting evidence, impact analysis, applicable policies and decision authority.

**Outputs:** Approved, rejected or returned proposal; decision rationale; accountable approver; effective date or conditions; updated authority state.

### 6. Record and maintain

Preserve approved context in governed repositories. Maintain versions, baselines, provenance, relationships, ownership, lifecycle state and history. Superseded context remains traceable where retention requirements apply; it must not be presented as current authority.

**Inputs:** Approved context changes and evidence.

**Outputs:** Authoritative versioned records, updated baselines, history and traceability.

### 7. Interpret and disseminate

Interpret relationships across context records and assemble relevant context for a specific consumer, task, decision or change. Enforce authorization and applicability. Deliver context through suitable interfaces to people, enterprise systems and agents.

**Inputs:** Governed context, consumer identity and permissions, task or query, applicable policies.

**Outputs:** Contextual views or packages, dependency and impact information, explanations, references to authoritative records and delivery evidence.

### 8. Observe, assure and improve

Evaluate whether context remains accurate, complete, current, consistent, accessible and useful. Compare observed organizational or implementation state with approved intent. Findings may trigger review, correction, a new Change Intention or an update to source context.

**Inputs:** Operational observations, implementation evidence, audit results, consumer feedback, incidents, regulatory changes and context-quality measures.

**Outputs:** Assurance findings, drift and quality assessments, review requests, improvement proposals and new lifecycle inputs.

## 3.3 Lifecycle feedback

The stages form a continuous lifecycle. For example, an operational incident may reveal that a process description is incomplete. A person or agent records the discovery with its source and evidence. The context is classified and related to the affected process, application and policy. Evaluation identifies dependent architecture and implementation records. A Change Intention is prepared if approved organizational context must change. An accountable owner reviews and approves or rejects the proposal. Approved changes are recorded and disseminated. Subsequent implementation and operational evidence is assessed against the updated intent.

Not every observation or implementation event is a Change Intention. A Change Intention is used when a proposed change affects governed organizational context.

The Change Intention itself is described in [change-intention.md](change-intention.md).
