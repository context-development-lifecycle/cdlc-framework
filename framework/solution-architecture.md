# CDLC solution architecture

> **Proposal draft v0.2.5 — subject to change.** Section 7 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 7.1 Solution-space model

CDLC proposes a context information infrastructure to make the discipline operational. The infrastructure is described at the logical architecture and capability level: it identifies the responsibilities and capabilities an implementation needs to support, while leaving technology selection, physical deployment and product composition open.

The infrastructure is not necessarily one platform or centralized system. It may be implemented through multiple integrated services, repositories and existing enterprise systems, provided that the required governance, authority, relationship, lifecycle and access semantics are preserved.

The solution-space model classifies the capabilities that may contribute to this infrastructure. A vendor or open-source project may provide one capability, several capabilities or an integrated implementation. The proposed capability domains are:

1. Context origination and generation
2. Context acquisition and integration
3. Context modelling and structuring
4. Context governance and lifecycle management
5. Context storage and persistence
6. Context inference and intelligence
7. Context retrieval and delivery
8. Context assurance and observability

These are capability categories, not lifecycle stages or a complete physical architecture. They are not a mandatory linear technology pipeline. The logical infrastructure model describes how the capabilities relate and which responsibilities must remain distinct; implementations may combine or distribute them in different ways.

## 7.2 Context origination and generation

Capabilities for capturing, eliciting, discovering, authoring and proposing organizational context. Examples include knowledge elicitation, AI-assisted authoring, decision capture, document extraction, requirements discovery, model generation and structured proposal preparation.

The originators are people and agents. Applications and repositories are the instruments through which context is expressed or recorded; they are not the originators of organizational intent.

## 7.3 Context acquisition and integration

Capabilities for acquiring context-bearing information and relevant metadata from existing systems and artifacts while preserving source, provenance, ownership and synchronization state. Examples include connectors to architecture repositories, policy systems, document repositories and decision records; document processing; metadata harvesting; and event-driven change detection. This capability does not include bulk ingestion or replication of operational customer, account, transaction, order or other business records into CDLC repositories.

Acquisition does not establish authority. Imported content must retain its source and be evaluated before it is treated as approved context. References to operational data sources, their schemas, contracts, ownership and access requirements may be acquired where relevant.

## 7.4 Context modelling and structuring

Capabilities for representing organizational concepts, entities, relationships, classifications and constraints in a consistent form. Examples include taxonomies, ontologies, semantic models, entity resolution, knowledge graphs, metadata models, architecture models and relationship mapping.

## 7.5 Context governance and lifecycle management

Capabilities for determining authority, ownership, approval, access, applicability, version, baseline, retention and lifecycle state. Examples include policy management, workflow, decision records, approval management, version control, lineage, access control and change governance.

This domain includes Change Intention workflows and the controls that distinguish proposed context from approved context.

## 7.6 Context storage and persistence

Capabilities for preserving governed context records, relationships, provenance, versions, baselines and history.

A CDLC implementation may use more than one persistence technology. A graph database, document store, relational database, object store or source repository may each serve a particular role. The choice of database does not, by itself, provide context governance.

The proposed Context Ledger Repository model defines logical repositories and governance properties independently of a particular storage engine.

## 7.7 Context inference and intelligence

Capabilities for interpreting context and relationships across repositories. These may include graph traversal, semantic reasoning, rules evaluation, dependency analysis, impact assessment, conflict detection, conformance analysis and bounded AI reasoning.

The inference layer is not the authoritative store. It operates over governed records and evidence, and its results should identify the records, relationships, rules and assumptions that support its conclusions.

## 7.8 Context retrieval and delivery

Capabilities for locating, assembling, filtering and delivering context for a particular task, decision or consumer. Examples include search, semantic retrieval, graph traversal, contextual assembly, APIs, agent interfaces and context services. Retrieval returns governed context; it does not turn external operational records into CLR content.

Retrieval must consider authorization, authority, applicability, version and currency. Returning semantically similar information is not sufficient if it is superseded, unauthorized or outside the consumer's scope.

## 7.9 Context assurance and observability

Capabilities for evaluating the quality and use of governed context and the consistency between approved intent and observed state. Examples include completeness and freshness measures, provenance checks, conflict detection, drift monitoring, audit evidence, usage telemetry, quality evaluation and control reporting.

Assurance results can initiate reviews or Change Intentions. An automated finding is evidence; it does not itself approve a change to organizational intent.

## 7.10 Operational data access and contextualized queries

Operational data access is an adjacent integration responsibility, not a CDLC context-acquisition or CLR-persistence capability. A CDLC implementation may maintain references to authoritative data sources, source-system identities, schemas, API contracts, data ownership, classification, access requirements and relevant policies. It may also help a consumer determine which source and interface are appropriate.

When a task requires operational records, the consumer or a separate query-orchestration layer accesses the source system through its established API or other authorized interface. The source system continues to govern the records, access decisions and transactional semantics. Retrieved records may be combined with CDLC context for a contextualized query, but are not thereby persisted as organizational context or copied into a CLR. Query orchestration may be implemented by an agent platform, application service, integration layer or other component; CDLC does not require that CDLC itself execute the query.

## 7.11 Three-plane logical architecture

The proposed architecture distinguishes three cooperating planes:

1. **Governed context plane:** CDLC lifecycle and governance capabilities, the Steering, Architecture and Code CLRs, context modelling, inference, retrieval and assurance. This plane maintains the authoritative governed representation of organizational context.
2. **Operational data plane:** Enterprise systems that remain authoritative for customer, account, payment, order, employee and other operational records. Their APIs and access controls remain the means by which those records are retrieved and changed.
3. **Query orchestration and agent plane:** Applications, agents or orchestration services that combine relevant CDLC context with authorized operational data when a task requires both. This plane respects the authority and authorization of each source and does not transfer operational records into the CLR merely because they were used in a query.

These are logical responsibility boundaries, not necessarily separate products, networks or deployment environments. An implementation may combine components physically while preserving the authority, persistence and access boundaries.

## 7.12 Cross-cutting capabilities

Identity, authentication and authorization; security, privacy and data protection; provenance and traceability; policy enforcement; version and baseline management; metadata and semantic interoperability; auditability and evidence; human decision and escalation workflows; reliability, availability and performance; monitoring and operational management. These controls apply across the context plane and any query-time access to operational data, while the relevant source system retains authority over its own records.
