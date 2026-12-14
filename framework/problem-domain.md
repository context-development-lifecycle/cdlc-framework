# The problem domain

> **Proposal draft v0.2.5 — subject to change.** Section 2 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 2.1 Organizational context as an enterprise asset

Organizations maintain operational data to execute and record business activity, and analytical data to understand performance and derive insight. They also need a governed representation of the organization itself: why it operates in particular ways, what it intends, how its capabilities, processes and systems relate, which constraints apply, who is accountable and what changes are permitted.

This proposal refers to this third dimension as **organizational context**. It is not a third transactional database, nor a copy of all enterprise information. It is a governed representation of organizational meaning, intent, structure, architecture, decisions, constraints, responsibilities and relationships. It includes information about business entities and data assets, but not the operational records representing individual instances of those entities.

A critical boundary must be maintained between describing data and holding data. A customer entity definition, its logical model, ownership, classification, retention requirements and approved API contract may be organizational context. A particular customer's name, address, account balance or payment history is operational data. The former may be governed through CDLC; the latter remains under the authority of the operational system responsible for maintaining it.

Operational data may inform analysis, assurance or a review of context. For example, evidence from process execution may indicate that an approved process model is incomplete or that a policy needs review. Such evidence does not automatically become a CDLC context record. It remains operational data or evidence held by its source system unless a governed context change is proposed and approved. CDLC may retain a reference to the source, the relevant evidence identifier, or a derived finding where necessary for traceability, without copying the underlying business records.

| Dimension | Primary concern | Typical examples |
|---|---|---|
| Operational data | What the organization does and what is happening | Transactions, customer records, orders, payments, events, operational states |
| Analytical data | What can be learned from operational and other data | Metrics, aggregates, reports, trends, analytical models |
| Organizational context | What the organization means, intends, permits, expects and how its parts relate | Policies, objectives, architecture, capabilities, decisions, processes, roles, constraints, dependencies |

These dimensions are related, but they have different authority and persistence responsibilities. Organizational context may describe and reference operational and analytical data assets. Operational or analytical evidence may trigger a context review. That does not make the underlying records part of organizational context or authorize their replication into a CLR. CDLC does not replace transactional systems, data platforms or existing systems of record for their respective domains.

## 2.2 What organizational context contains

The proposed classification begins with four subject domains.

![The four subject domains of organizational context, with cross-cutting concerns](../diagrams/context-domains.svg)

**Business:** Strategy and objectives; value streams; business capabilities; products and business services; functions and processes; stakeholders and partners; organizational structures, roles and responsibilities; operating models; business policies and obligations.

**Data and information:** Information concepts; data entities and relationships; data assets; information flows; ownership and stewardship; data quality, classification, retention and use constraints.

**Application:** Software products and systems; applications and application components; application services; APIs and interfaces; integrations; application interactions, dependencies and behaviour.

**Technology:** Technology platforms and components; infrastructure; hosting and runtime environments; networks; deployment architecture; technology services; technology standards and constraints.

Security, privacy, risk, compliance, resilience, performance, accessibility and regulatory obligations apply across these domains. They should be represented as cross-cutting concerns, not isolated into a separate organizational silo.

### Information scope and classification boundary

The four subject domains above classify what organizational context is about. They do not, by themselves, determine whether a particular item belongs in a CDLC repository. CDLC therefore proposes a separate scope classification, informed by established enterprise architecture and data management practices.

**A. Governed organizational context.** Information that describes organizational identity, intent, structure, semantics, architecture, policies, decisions, capabilities, responsibilities, constraints and relationships. Examples include business capability models, process models, business rules, architecture decisions, logical data models, data ownership, information classification policies, application interfaces and approved API contracts.

**B. External operational data.** Records and events created or maintained through the execution of business operations. Examples include customer profiles, account records, balances, payment and order transactions, invoices, employee records, inventory instances and operational events. These remain in their authoritative source systems and are accessed through the interfaces and authorization mechanisms provided by those systems. They are not acquired into CDLC CLRs as organizational context.

**C. Contextual references and access metadata.** Information needed to describe, identify, govern or locate external data assets without replicating their records. Examples include source-system identifiers, data definitions, schemas, API specifications, ownership and stewardship, classification, lineage, retention rules, access requirements and interface relationships. Relevant portions may be governed as organizational context. Not every technical metadata item belongs in CDLC; purely physical or operational metadata may remain with the platform that manages it.

A task may also require **query-time operational data**. In that case, an authorized consumer or orchestration layer retrieves the required records from their authoritative source and combines them with relevant CDLC-governed context for the duration of the task. This is a contextualized query, not a transfer of operational data ownership or a change to the scope of the CLR.

### Classification dimensions and framework relationships

The proposed CDLC classification uses distinct dimensions rather than one overloaded taxonomy:

1. **Subject or domain:** Business, Data and Information, Application, Technology, with cross-cutting concerns such as security, privacy, risk and compliance.
2. **Information type:** for example, business concept, policy, architecture record, data definition, master data, reference data, transactional data, event data or metadata. These labels describe the kind of information; they do not alone determine CDLC scope.
3. **Representation level:** conceptual, logical, physical or instance. A conceptual or logical representation may be context; a physical schema or interface contract may be context where it expresses an approved organizational design; an individual business instance remains operational data.
4. **Authority and lifecycle state:** source authority, proposed, evaluated, approved, superseded, observed or historical, with ownership, applicability and effective period recorded as needed.

These dimensions are complementary. For example, a Customer entity definition may be classified as Data and Information / data definition / logical representation / approved context. A particular customer record may be classified as Business / master data / instance / held by the customer management system. The shared subject does not imply shared repository or authority.

The classification is informed by, but is not identical to, established frameworks. TOGAF provides architecture-domain and data-architecture concepts for representing data entities, data components and their relationships to applications. The Zachman Framework provides a descriptive structure, including the six interrogatives, rather than a CDLC repository-scope rule. DAMA-DMBOK distinguishes data management concerns and data types such as master, reference, transactional and metadata. COBIT contributes governance, ownership, classification and control perspectives. ITIL contributes service configuration and service-management information. CDLC must map to these concepts without claiming that any one of them already defines the CDLC boundary.

### Descriptive perspectives

A second axis describes the question being asked about a subject. The six interrogatives—**What, How, Where, Who, When and Why**—are drawn from the descriptive classification used by John A. Zachman's **Zachman Framework for Enterprise Architecture**. CDLC credits that source explicitly and reuses the interrogatives as a descriptive dimension for classifying organizational context.

CDLC is not adopting the Zachman Framework in its entirety. In particular, this use of the six interrogatives does not adopt or reproduce the framework's full matrix, audience perspectives or classification structure. The CDLC-specific definitions below explain how the interrogatives are applied to context records; they should be read alongside, not as a replacement for, the originating framework.

- **What:** entities, objects, information and resources.
- **How:** activities, processes, behaviours and methods.
- **Where:** locations, environments, deployment and distribution.
- **Who:** actors, roles, ownership and accountability.
- **When:** events, states, timing, sequencing and lifecycle.
- **Why:** objectives, motivation, rationale, policy and constraints.

**Attribution:** John A. Zachman, *The Zachman Framework for Enterprise Architecture* (Zachman International). See the references and concept lineage register in Section 4 ([lineage/references.md](../lineage/references.md) and [lineage/register.md](../lineage/register.md)).

### Relationship to state and intent

A third axis distinguishes the relationship of a statement to organizational state:

- **Does:** what currently exists or occurs, based on observation or evidence.
- **Should:** what is expected or approved.
- **Can:** what is possible, permitted or supported by available capability and authority.
- **Wants:** what a stakeholder or group desires or proposes.

These axes are a proposed CDLC classification model, not an existing standard taxonomy. Their purpose is to prevent materially different statements from being treated as equivalent. Current behaviour is not automatically approved intent; capability is not permission; a stakeholder's desired outcome is not automatically an organizational commitment.

## 2.3 Context developed for human consumption

The context used by an organization has historically been assembled through human collaboration. Domain experts contribute knowledge from their areas; architects and analysts connect that knowledge across domains; business stakeholders clarify objectives and constraints; and engineers test whether proposed interpretations are workable. The process is iterative because the initial information is often partial, ambiguous or inconsistent. Participants retrieve additional material, question assumptions, validate details, reconcile differences and refine the resulting representation.

The output is a working body of context that is sufficiently complete for a particular decision or activity, not necessarily a complete representation of the organization. Its quality depends partly on the people involved, the scope and timing of the exercise, and the conversations that surround the recorded artifacts.

As work moves through SDLC stages, context is handed from one team to another. Requirements inform design; design informs implementation; testing and operations return evidence and discoveries. These handovers are supported by documents and systems, but also by meetings, reviews, workshops and direct conversations. People supply interpretation, remember prior decisions, identify the right subject matter experts and explain what a document leaves implicit.

This human-mediated continuity has been a practical part of how organizations develop and maintain software. It is also difficult to scale. Context may be incomplete, duplicated or inconsistent; its rationale may remain in conversations; and records can become stale when the organization changes.

## 2.4 What changes with non-human intelligence

Agents change both the scale and the speed of context consumption and production. They can retrieve broadly across repositories, systems and artifacts in seconds, and can generate designs, requirements, code, analysis and other information at a rate that is difficult for human review processes to match.

However, retrieval is not the same as validation or shared understanding. An agent may retrieve several conflicting representations without knowing which one is authoritative. It may use a superseded policy, apply a design outside its intended scope, or treat an observation as an approved requirement. It may generate information that is duplicated, unnecessarily extensive, incomplete or incorrect. Unlike people participating in established SDLC collaboration, agents do not necessarily engage in the same conversations and review practices through which context has traditionally been challenged and reconciled.

The problem is therefore not just that agents need faster access to information. The organization must be able to govern the context they consume and the information they produce. It must establish provenance, authority, state, applicability and relationships, and provide mechanisms to evaluate generated or acquired material before it becomes part of an approved context baseline.

The pace of consumption also changes the rate at which context can become stale. Information that was adequate for a human team working through a sequence of reviews and handovers may be reused by multiple agents across many tasks before the next human review occurs. A previously tolerable delay between a change in organizational intent and the update of dependent context can therefore become a material source of error.

CDLC does not assume that agents can or should replace human collaboration. It establishes a governed context foundation that supports human decisions and machine activity, while preserving accountability for the approval of organizational intent.

## 2.5 From enterprise information to governed context

Context is not simply all the information an organization possesses. It is a governed representation of organizational meaning and relationships, selected and structured from context-bearing information such as policies, decisions, architecture, processes, roles, obligations, models and organizational knowledge. It may describe operational data assets and reference their authoritative systems, but it does not incorporate the underlying customer, transaction or other business records into the governed context.

The term *materialized representation* describes the context being maintained; it does not prescribe a particular database, physical replication strategy or query technology. Context records may be persisted across governed repositories and linked to authoritative external systems. Their purpose is to make organizational meaning, authority and relationships explicit and maintainable, not to duplicate source records.

For CDLC, this abstraction must support several properties:

- **Identifiable:** Context elements have stable identities and can be distinguished from one another.
- **Machine-readable:** Their structure and meaning can be processed by software, not only interpreted from unstructured documents.
- **Queryable:** Authorized consumers can retrieve elements and relationships according to a question, task or scope.
- **Resolvable:** References and relationships can be followed to the relevant records, dependencies, sources and applicable versions.
- **Traceable:** Provenance, changes, decisions and evidence can be followed through their history.
- **Governable:** Ownership, authority, approval state, applicability and lifecycle status can be established.
- **Maintainable:** Changes in the organization and its operations can trigger evaluation and updates to affected context.

This abstraction does not contain or replace operational, analytical or transactional systems, nor does it claim their domain authority. It provides a governed contextual layer that describes relevant information and relationships and can direct authorized consumers to external sources when operational records are required.

CDLC establishes the discipline for creating and maintaining that layer, and proposes the logical information infrastructure needed to support it. The discipline governs how context is originated, acquired, structured, evaluated, approved, recorded, interpreted, disseminated and assured. The infrastructure provides the capabilities through which those activities are performed consistently and at enterprise scale.
