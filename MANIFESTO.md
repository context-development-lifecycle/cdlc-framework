# Engineering the Context Behind Software
## The Context Development Lifecycle Manifesto

**Version:** 0.1.0  
**Status:** Proposal Draft — Open for Discussion and Collaboration  
**Last updated:** December 2026  
**Project:** Context Development Lifecycle (CDLC)

> This is the founding manifesto, v0.1.0, kept as published. The framework has since been developed further: where the [framework documents](framework/) (proposal v0.2.5) differ from it, including the definition of CDLC, they take precedence. See [CHANGELOG.md](CHANGELOG.md).

---

## 1. The changing nature of software development

Software development has evolved considerably over the past several decades. The Software Development Lifecycle (SDLC) established a disciplined way to move from business needs and requirements through architecture, design, development, testing, deployment and operations.

These activities are interconnected. Each depends on knowledge and decisions established elsewhere in the lifecycle.

Business objectives inform requirements. Requirements shape architecture. Architecture guides implementation. Testing validates implementation against expectations. Operational experience informs subsequent changes.

Historically, the continuity between these activities has depended heavily on people.

Meetings, workshops, design reviews, documentation, architectural decisions, requirements, tickets and conversations have served as the mechanisms through which context is transferred, interpreted and maintained.

People do considerably more than communicate information. They interpret incomplete documentation, reconcile conflicting decisions, recognize outdated assumptions, understand organizational history and know when something requires clarification. They carry knowledge that may never have been formally recorded.

This human-mediated model has served software development for decades. Its pace and limitations were compatible with predominantly human-led engineering.

**Agent-enabled software development fundamentally changes this model.**

AI agents can participate in activities across the development lifecycle, consume information from multiple systems, make recommendations and increasingly execute engineering work with limited human intervention.

They operate at a different pace and can act across organizational and technical boundaries.

However, access to information is not the same as understanding its authority, relevance, currency or relationship to other decisions.

An agent encountering conflicting architectural decisions cannot safely rely on institutional memory to determine which one governs. A document does not become authoritative simply because it is accessible. A stakeholder's desired outcome does not automatically become approved organizational intent. An implementation passing its tests does not establish that it conforms to the organization's architectural intent.

The mechanisms that historically transferred context between human participants are not sufficient as the sole foundation for agent-enabled development.

The challenge is not that organizations lack knowledge, architecture practices or governance. They have invested decades developing these disciplines.

The challenge is that the context governing their systems is distributed across organizational boundaries, disciplines, repositories, tools and people. Its authority, relationships, ownership and evolution are not always consistently represented or maintained.

As software development becomes increasingly agent-enabled, this becomes a fundamental architectural concern.

## 2. Organizational context and intent

Every enterprise operates with an extensive body of context that informs what it builds, how it operates and how it evolves.

This context includes business objectives, products, services, business capabilities, operating processes, organizational structures, information, data, applications, technology platforms, policies, standards, architectural decisions, constraints and obligations.

It originates from different stakeholder groups and is expressed through different disciplines and systems.

A useful starting point for understanding this context is to distinguish the architectural subjects it concerns.

### 2.1 The domains of organizational context

This proposal adopts four primary architectural domains as an initial classification, drawing on established Enterprise Architecture practice.

**Business domain**

Describes what the organization does, why it does it and how it delivers value.

It includes:

- Business strategy and objectives.
- Business capabilities and value streams.
- Business functions and processes.
- Products and business services.
- Stakeholders, customers and partners.
- Organizational structures, people, roles and responsibilities.
- Business policies and operating models.

**Data and information domain**

Describes the information an organization manages, creates, exchanges and depends upon.

It includes:

- Business information concepts.
- Data entities and relationships.
- Data assets and information models.
- Data ownership and stewardship.
- Information flows and exchanges.
- Data classification, quality and retention requirements.

**Application domain**

Describes the software applications and application capabilities that support business operations and manage information.

It includes:

- Software products and systems.
- Applications and application components.
- Application services.
- APIs and interfaces.
- Application interactions and integrations.
- Application dependencies and behaviour.

**Technology domain**

Describes the technology foundations that support applications, information and business operations.

It includes:

- Technology components and platforms.
- Infrastructure and hosting environments.
- Networks and connectivity.
- Runtime environments.
- Deployment architecture.
- Technology services and standards.

These domains are interdependent, not isolated classifications.

For example, a payment business service may depend on several business processes, application services, application components, data entities, technology services and security controls.

A change to one architectural subject can therefore have implications across several others.

Security, access control, risk, compliance, resilience and other governance concerns cut across these domains. They should not be treated as isolated concerns belonging exclusively to one domain.

This classification is a starting proposal for CDLC. Its completeness, boundaries and relationship to existing Enterprise Architecture taxonomies are open for industry discussion.

### 2.2 Different dimensions of organizational context

Within each domain, organizational context can be understood through four different dimensions:

**Does — What exists or happens today?**

The current or observed state of the organization, its systems, processes, capabilities and operations.

**Should — What is expected or approved?**

The intended state established through organizational decisions, requirements, policies, architectural decisions and governance.

**Can — What is possible or permitted?**

The capabilities, permissions, resources and constraints that determine what the organization or its systems can do.

**Wants — What stakeholders desire or aspire to achieve?**

The objectives, expectations, proposed changes and desired future states expressed by different stakeholders.

These dimensions are related, but they are not interchangeable.

What an organization does today may not conform to what it has approved. What it can do does not necessarily mean it should do it. What stakeholders want does not automatically become approved organizational intent.

Consider a payment platform:

- It does process payments today.
- It should enforce approved authorization and fraud controls.
- It can support additional payment methods with its existing capabilities.
- Its stakeholders want to introduce new payment experiences.

These are different expressions of context. They have different origins, authorities and implications.

CDLC must account for these differences rather than treating every discovered statement, document or stakeholder request as established organizational intent.

### 2.3 The fragmentation problem

Organizational context exists across enterprise architecture repositories, requirements management systems, IT service management platforms, application and code repositories, data catalogues, identity systems, policy repositories, documents, spreadsheets, email, collaboration platforms and individual expertise.

The same subject may be described differently across these sources. Decisions may conflict. Documents may be outdated. Ownership may be unclear. An approved exception may exist only in a meeting record. A policy may have changed without its architectural implications being reflected elsewhere.

Experienced people often compensate for these gaps through institutional knowledge, relationships and judgment.

Agent-enabled systems cannot safely assume that this implicit understanding exists.

The problem is not simply information accessibility. It is the absence of consistently governed relationships between information, organizational authority, approved intent and realized systems.

## 3. The need for a Context Development Lifecycle

The SDLC governs the development and evolution of software systems.

But the organizational context that informs those systems also evolves.

Business objectives change. Products evolve. Processes are redesigned. Policies are revised. Data definitions change. Architecture decisions are introduced or superseded. Technology capabilities emerge and become obsolete.

These changes are interconnected.

A change to an enterprise policy may affect architecture. An architectural change may affect application behaviour. A change in application behaviour may require changes to processes, data and operational controls.

These changes need to be understood, evaluated and governed in relation to the existing organizational context.

The Context Development Lifecycle (CDLC) proposes a distinct discipline for this purpose.

**The Context Development Lifecycle (CDLC) is the discipline through which an organization governs the origination, evolution, recording and dissemination of its organizational context and intent. It establishes how context expressed by people and agents is identified, classified, proposed, evaluated, approved, recorded and maintained as an authoritative, machine-readable body of organizational knowledge. It enables that governed context to be interpreted and consumed by people, systems and autonomous agents across the enterprise.**

**Changes to governed context are managed through Change Intentions, with approval of organizational intent remaining an accountable human decision. Context is maintained in governed, versioned Context Ledger Repositories (CLRs), with an inference layer enabling its discovery, interpretation, impact assessment and dissemination.**

CDLC establishes a lifecycle for the different forms of organizational intent, their relationships, their authority and their evolution.

It does not replace existing Enterprise Architecture practices, business architecture disciplines, governance processes or the SDLC.

It provides an operational discipline through which their outputs and decisions can be maintained as connected, governed and machine-consumable context.

## 4. How organizational intent evolves

CDLC recognizes that organizational context does not emerge from a single source or stakeholder.

It is continuously informed by business strategy, product management, architecture, security, compliance, operations, engineering, customers and other participants.

A stakeholder may identify a new requirement, propose a policy change, discover an architectural constraint or identify a discrepancy between approved design and implementation.

These inputs can initiate or inform changes to governed context.

### 4.1 Change Intention

A Change Intention (CHI) is a formal proposal to change governed organizational context.

It is evaluated against the applicable approved baseline and the context it affects.

A CHI should make the proposed change understandable and reviewable, including:

- The context and baseline against which the change is proposed.
- The intended change and its rationale.
- The records, decisions and constraints affected.
- Dependencies and potential conflicts.
- The implications for related architectural subjects.
- The proposed realization and relevant stakeholders.

A CHI is not simply a change request or a development ticket. It represents a proposed change to the context governing the organization and its systems.

### 4.2 Review and approval

Proposed changes require evaluation against existing context, organizational constraints, policies, architecture and dependencies.

The review process may involve multiple stakeholders and disciplines.

Approval remains a human responsibility.

An agent or inference mechanism may discover dependencies, identify conflicts, provide impact assessments and support reviewers. It does not acquire organizational authority to approve intent.

Approved changes become part of the applicable governed baseline.

Rejected proposals do not alter the approved baseline.

### 4.3 Recording and evolution

Approved context must be recorded with sufficient information to establish its authority, ownership, provenance, version and history.

Context also needs a lifecycle beyond its initial approval.

It may be revised, superseded, retired or replaced as the organization evolves.

Its relationships to other context and to realized systems must remain traceable.

Not every change discovered during development requires a CHI. Observations, implementation evidence, audit findings and conformance results may be recorded through other governed mechanisms.

The distinction between a proposed change to intent and evidence of what has actually been implemented is fundamental to CDLC.

## 5. The relationship between CDLC and SDLC

CDLC and SDLC are complementary disciplines with a continuous, two-way relationship.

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

## 6. The Context Ledger Repository

A Context Ledger Repository (CLR) provides the governed record of a particular body of organizational context.

It is a versioned, machine-readable and content-agnostic repository of records, with support for baselines, controlled changes, ownership, access, lifecycle state, history and traceability.

The CLR is responsible for preserving records and their governance metadata. It does not independently interpret their meaning or determine relationships between them.

A CDLC implementation uses separate CLRs for different categories of context, reflecting their distinct governance requirements.

### 6.1 The three ledgers

The proposed CDLC model identifies three ledgers.

**Steering Ledger — Intent as rules**

Contains the organization's steering knowledge and constraints.

Examples include:

- Policies and standards.
- Principles and patterns.
- Architecture decision records.
- Governance rules and constraints.
- Machine-checkable lenses.

It establishes the rules and boundaries within which organizational architecture and systems are expected to evolve.

**Architecture Ledger — Intent as design**

Contains the living representation of the organization's architectural design.

It includes:

- Business and product architecture.
- Process architecture.
- Data and information architecture.
- Application architecture.
- Technology architecture.
- Relationships, dependencies and architectural decisions.

It represents how the organization intends its business and systems to be structured and operate.

**Code Ledger — Evidence of realization**

Contains information about the realized implementation and its conformance to approved intent.

Examples include:

- Implementation metadata.
- Automated audit results.
- Conformance evidence.
- Detected architectural drift.
- Relationships between approved architecture and implementation.

The Code Ledger is populated through automated audits and evidence collection, not through Change Intentions.

The three ledgers are maintained in separate CLRs. They are linked through their records and relationships, but retain distinct ownership, authority, access and governance characteristics.

Together, they provide the governed context and realization evidence required by CDLC.

## 7. The role of the inference layer

Storing organizational context in governed repositories is necessary, but storage alone does not make that context useful to people and agents.

The context must be interpreted, related, discovered and assembled according to the needs of a particular activity.

The inference layer provides this capability.

It operates across the CLRs to make organizational context discoverable and actionable.

Its responsibilities include:

- **Context discovery:** Finding relevant records and relationships for a particular query or engineering activity.
- **Relationship interpretation:** Understanding how business, information, application and technology context relate.
- **Impact analysis:** Identifying the context and systems affected by a proposed change.
- **Conflict analysis:** Evaluating proposed changes against approved policies, constraints and architectural decisions.
- **Context assembly:** Providing appropriately scoped context to people, agents and engineering systems.
- **Conformance assessment:** Evaluating realized implementation against approved architectural intent.
- **Drift detection:** Identifying divergence between approved and realized states.

The inference layer may combine deterministic analysis, graph-based relationships, program analysis and carefully bounded model reasoning.

Its results should be explainable and traceable to the underlying governed context.

The inference layer does not replace the CLR as the source of governed records. Nor does it replace human authority over organizational decisions.

It makes the organization's governed context usable at the pace and scale required by agent-enabled development.

## 8. A continuous relationship

CDLC is not a one-time exercise performed before software development begins.

Organizational context continues to evolve throughout the life of a system.

A business decision may initiate a change to steering intent. An approved change may result in an architectural modification. An architectural change may require implementation changes. Automated audits establish evidence of realization and identify divergence.

Operational observations may expose new requirements, constraints or architectural considerations, initiating further changes.

This creates a continuous relationship:

**Organizational context → Governed intent → Approved changes → Architectural realization → Implementation → Conformance evidence → Evolving context**

The relationship is not necessarily linear. A change may affect multiple domains, cross several stages or require only a subset of the lifecycle.

What matters is that the changes, decisions and relationships remain governed and traceable.

## 9. Principles of CDLC

This proposal is founded on the following principles.

**1. Organizational context is an architectural concern.**

The context governing systems must be treated as a first-class concern of enterprise architecture and engineering.

**2. Context has a lifecycle.**

Context is created, proposed, evaluated, approved, recorded, revised, superseded and retired.

**3. Intent and realization are distinct.**

What an organization approves and what its systems actually do are different states that must be related and continuously assessed.

**4. Authority must be explicit.**

Context must carry sufficient information to establish its ownership, provenance, authority and lifecycle state.

**5. Approval remains human.**

Agents may assist with discovery, evaluation and analysis. Organizational intent requires accountable human approval.

**6. Context must be machine-consumable.**

People and machines must be able to access governed context through appropriate interfaces.

**7. Context is interconnected.**

Business, information, application and technology context cannot be governed as unrelated collections of records.

**8. Realization must be verifiable.**

Approved intent must be traceable to architecture and implementation, with conformance evidence and drift made visible.

**9. CDLC complements existing disciplines.**

It builds on established Enterprise Architecture, business architecture, governance and software development practices rather than replacing them.

**10. Governance must scale with execution.**

The pace of engineering execution must not exceed the organization's ability to establish, communicate and verify the intent governing that execution.

## 10. An invitation to collaborate

The Context Development Lifecycle is proposed as an industry discipline, not as a proprietary vocabulary or a finished standard.

Its foundations draw upon decades of work in Enterprise Architecture, software engineering, business architecture, information management, governance and systems engineering.

However, agent-enabled development introduces new requirements for how organizational context is represented, maintained, interpreted and consumed.

These requirements deserve broader industry discussion and collective development.

This proposal is an invitation to enterprise architects, business architects, software architects, platform engineers, AI researchers, governance professionals, technology leaders and practitioners to contribute.

Areas where collaboration is particularly valuable include:

- The classification and ontology of organizational context.
- The relationship between organizational intent and realized state.
- The Change Intention model and its governance lifecycle.
- The design and responsibilities of Context Ledger Repositories.
- The relationship between CDLC and established Enterprise Architecture practices.
- Context interoperability and machine-readable representations.
- Inference architectures and graph-based context discovery.
- Context consumption by AI agents and engineering systems.
- Conformance assessment, traceability and architectural drift.
- Adoption patterns and practical implementation guidance.

The proposal will evolve through discussion, criticism, experimentation and contributions from the wider community.

Disagreement is welcome. Existing frameworks and practices should be acknowledged, examined and built upon. New concepts should be introduced only where they address a clearly articulated need.

**The objective is not to establish another framework for its own sake. It is to develop a discipline that helps organizations preserve architectural integrity, governance and human oversight as software development becomes increasingly autonomous.**

The context behind software deserves the same engineering discipline as the software itself.

**Join the discussion. Challenge the assumptions. Help shape CDLC.**
