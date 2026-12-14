# CDLC, enterprise architecture and related disciplines

> **Proposal draft v0.2.5 — subject to change.** Sections 4.1, 4.2, 4.4 and 4.5 (section 4.3 is in lineage/README.md) of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 4.1 Relationship to enterprise architecture

Enterprise architecture describes and guides the structure and evolution of an enterprise across business, information, application and technology concerns. CDLC addresses the lifecycle and governance of the context on which architecture and other organizational decisions depend.

The disciplines are complementary:

- Enterprise architecture provides models, viewpoints, methods and practices for understanding and shaping the enterprise.
- CDLC provides lifecycle controls for originating, relating, evaluating, approving, maintaining and disseminating the context represented by those models and decisions.
- Architecture artifacts and decisions can become governed context records.
- Changes proposed through CDLC can initiate architecture assessment and architecture work.
- Architecture work can originate new context and propose changes to existing governed context.

CDLC does not prescribe a replacement for enterprise architecture methods.

## 4.2 Relationship with TOGAF and other professional frameworks

CDLC should be developed in dialogue with established frameworks, standards, professional bodies and certification communities. These bodies have accumulated methods, terminology, models, controls and implementation experience that should be reused where appropriate rather than duplicated under new names.

The purpose of alignment is not to make CDLC a wrapper around existing frameworks, nor to claim that their methods are interchangeable. It is to establish explicit correspondences between concepts, records, activities, roles and governance mechanisms. Those correspondences allow organizations to connect CDLC with practices they already use, preserve investments in existing methods and identify where additional CDLC capabilities are needed.

The following are initial alignment areas. They are candidate mappings, not claims of formal equivalence or endorsement.

| Framework or body | Concepts and practices relevant to CDLC | Proposed treatment in CDLC | Mapping status |
|---|---|---|---|
| **Zachman Framework for Enterprise Architecture** — John A. Zachman / Zachman International | The six interrogatives (What, How, Where, Who, When, Why); structured description of an enterprise from distinct perspectives | Explicitly credit and reuse the six interrogatives as a descriptive classification dimension. Do not imply adoption of the complete Zachman matrix or its perspectives. Define a crosswalk from CDLC context domains and record types to relevant interrogatives where useful. | Partial concept reuse identified; detailed crosswalk remains open |
| **TOGAF Standard** — The Open Group | Architecture Development Method (ADM); Business, Data, Application and Technology Architecture; architecture content, including data entities, data components and application/data relationships; architecture governance | Map CDLC context domains and records to relevant TOGAF architecture content and work products. Use TOGAF Data Architecture to describe data entities, data components and their relationships to applications without treating the architecture repository as the store for operational instances. Preserve the distinction between CDLC and the TOGAF ADM. | Alignment areas identified; detailed mapping requires practitioner review |
| **AWS Well-Architected Framework** — Amazon Web Services (AWS) | Cloud Foundations and Cloud Workloads; workload architecture review; architectural trade-offs and best practices across Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability; AWS Well-Architected Lenses | Map applicable organizational cloud guardrails, workload requirements, architecture decisions, constraints and review outcomes to CDLC context. Cloud Foundations can inform organization-wide steering context and reusable platform guardrails; Cloud Workloads guidance can inform workload-level architecture decisions and reviews. Record applicable decisions, rationale, exceptions and approved changes through the organization's existing governance and CDLC lifecycle. Review findings and operational evidence may inform assurance or initiate a Change Intention where governed context needs to change. Preserve the AWS-specific scope of its guidance; CDLC remains cloud- and vendor-neutral and does not replace AWS Well-Architected reviews or the AWS Well-Architected Tool. | Candidate alignment; detailed crosswalk to Cloud Foundations, Cloud Workloads and relevant Lenses requires practitioner review |
| **ITIL** — PeopleCert / AXELOS framework lineage | Service management, service configuration, configuration items and relationships, change enablement, incident and problem management, continual improvement | Map service models, service dependencies and relevant configuration descriptions to CDLC context. Keep operational service-management records and configuration-management responsibilities in their established systems where appropriate; CDLC governs the organizational context and relationships it adopts. | Candidate mapping |
| **COBIT** — ISACA | Governance and management objectives, accountability, information quality, security, classification, control and assurance | Map governance responsibilities, ownership, classification, control requirements and assurance evidence to CDLC authority and lifecycle capabilities. Apply relevant controls to both context and operational data while preserving their separate ownership and repositories. | Candidate mapping |
| **DAMA-DMBOK** — DAMA International | Data governance, data architecture, metadata, data modelling, stewardship, quality and data lifecycle practices; distinctions among master, reference, transactional and metadata concerns | Reuse data-management terminology to classify external operational data and context-bearing definitions or metadata. A data type such as master data or transaction data does not, by itself, make its individual records CDLC context. CDLC may govern the definitions, ownership, classification, lineage and access contracts associated with those assets. | Candidate mapping; detailed scope crosswalk required |
| **ISO/IEC 42001** | AI management-system requirements, roles, risk treatment, controls and continual improvement | Map relevant AI governance context, responsibilities, risk and control records, and evidence to CDLC. CDLC does not itself confer ISO/IEC 42001 conformity. | Candidate mapping |
| **ISO/IEC 27001** | Information security management-system requirements, policies, controls, risk treatment and evidence | Map relevant security policies, control applicability, ownership, exceptions and evidence to CDLC context records. CDLC does not replace an information security management system or confer certification. | Candidate mapping |
| **BIZBOK and business architecture practices** — Business Architecture Guild and practitioner community | Business capabilities, value streams, organization, information and business relationships | Align business-domain context and architecture relationships with established business architecture concepts and vocabulary. | Candidate mapping |
| **Agile and Scrum practices** | Iterative planning, refinement, review, feedback and adaptation | Define practical touchpoints for identifying context changes, proposing CHIs and returning delivery evidence without adding a parallel ceremony to every work item. | Relationship described; implementation patterns remain open |

### AWS Well-Architected Framework: proposed CDLC relationship

The AWS Well-Architected Framework is relevant to CDLC as a workload-architecture assessment and improvement framework. It is not an enterprise architecture lifecycle and should not be presented as equivalent to TOGAF or as a general-purpose replacement for an organization's architecture governance. Its guidance is specific to designing and operating workloads in the AWS Cloud.

The current AWS framework is organized into two broad areas:

- **Cloud Foundations:** organization- and account-level capabilities used to govern the cloud environment, establish foundational guardrails and provide shared services to workload teams. These concerns may inform CDLC Steering Ledger records such as cloud policies, approved patterns, platform constraints, security requirements and reusable guardrails.
- **Cloud Workloads:** workload-level architecture guidance organized around six pillars: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. These concerns may inform Architecture Ledger records, workload requirements, design decisions, trade-offs, constraints and review criteria.

The six pillars should be attributed to AWS when referenced in CDLC material. CDLC should not redefine them as original CDLC categories. Instead, it can provide a governed context in which an organization records which AWS practices it has adopted, how they apply, who owns them, what exceptions have been approved and which workload decisions rely on them.

A Well-Architected review can produce findings and improvement recommendations. Those findings are evidence or inputs to organizational decision-making; they do not automatically change approved context. Where a finding leads to a proposed change in an approved standard, reference architecture, guardrail or other governed record, the organization can initiate a Change Intention and follow its normal approval process. Implementation and operational evidence can subsequently be used in CDLC assurance activities.

AWS also provides Well-Architected Lenses for additional technology-, industry- or workload-specific guidance. CDLC crosswalks should identify the particular Lens and version where one is used, rather than treating all Lens guidance as universally applicable. The AWS Well-Architected Tool is an implementation tool for conducting and tracking reviews; it is not a CDLC component requirement.

This relationship is illustrative, not prescriptive. Organizations using other cloud providers, hybrid environments or on-premises infrastructure may map equivalent architecture principles and review practices from their chosen frameworks without adopting AWS-specific controls or terminology.

## 4.3 Concept lineage, attribution and crosswalks

Section 4.3 is kept with the concept lineage register in [lineage/README.md](../lineage/README.md).

## 4.4 Certification and professional communities

CDLC should invite participation from enterprise architecture practitioners and TOGAF-certified professionals; IT service management practitioners, including ITIL communities; governance, risk and compliance professionals; data management and data governance professionals; AI governance and assurance practitioners; Agile coaches, product leaders and engineering leaders; and researchers in software architecture, information systems, knowledge representation and AI.

The objective is not to create competing certifications prematurely. The initial objective is to establish a coherent discipline and identify the competencies, practices and assessment criteria that may later support education, professional development and certification.

## 4.5 Relationship to ADLC

The Agentic Development Lifecycle (ADLC) concerns the lifecycle through which agent-enabled software is specified, designed, built, tested, deployed, operated and improved. CDLC is broader.

ADLC is one important consumer and contributor to CDLC. Agents participating in ADLC require relevant, authorized and current context: for example, domain definitions, business rules, approved architecture, API contracts, security requirements and design constraints. Actual customer profiles, account balances and payment transactions are not development context and are not placed in CLRs. If a development task legitimately requires operational data, access is made through the authoritative source system's approved interface and controls. Development and testing should use appropriately controlled synthetic or approved test data where possible. Agent discoveries may produce evidence or proposals that enter the CDLC lifecycle, but do not automatically become approved context.
