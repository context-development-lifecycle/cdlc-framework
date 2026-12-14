# Concept lineage register

> **Proposal draft v0.2.5 — subject to change.** The register required by section 4.3 ([README.md](README.md)). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

One record per concept that CDLC borrows, adapts or intentionally aligns with an external framework. The fields and relationship types are those of section 4.3. A field is marked *to be established* where the proposal does not yet say; no field is filled by assumption.

## Records

### L-1 · The six interrogatives

| Field | Value |
|---|---|
| Source | Zachman Framework for Enterprise Architecture — John A. Zachman, Zachman International |
| Source location | The six interrogatives: What, How, Where, Who, When and Why. Edition or version: *to be established*. References 1 and 2 in [references.md](references.md) |
| Relationship type | **Adapted** (a partial concept reuse, section 4.3). CDLC narrows the interrogatives to one classification axis for context records, with its own definitions of how each applies; see *Semantic treatment* |
| CDLC application | Descriptive perspectives: the second classification axis ([problem-domain.md, section 2.2](../framework/problem-domain.md#descriptive-perspectives)) |
| Semantic treatment | Used as one classification axis for context records, with CDLC-specific definitions of how each interrogative applies. CDLC does not adopt or reproduce the framework's full matrix, audience perspectives or classification structure |
| Interoperability mapping | Crosswalk from CDLC context domains and record types to the interrogatives, where useful: *to be established* (section 4.2: "detailed crosswalk remains open") |
| Attribution and rights | Credited at the point of use in section 2.2. Required citation, trademark notice and reproduction terms: *to be established* |
| Status and stewardship | Proposed. Maintainer and source version checked: *to be established* |

## Candidate mappings

Section 4.2 identifies these alignment areas. Each becomes a record above when its crosswalk is proposed. The status column is the proposal's own.

| Framework or body | CDLC areas it touches | Status in section 4.2 |
|---|---|---|
| TOGAF Standard — The Open Group | Context domains and records; Data Architecture for data entities, data components and their relationships to applications; distinction from the ADM | Alignment areas identified; detailed mapping requires practitioner review |
| AWS Well-Architected Framework — Amazon Web Services | Cloud Foundations to Steering Ledger guardrails; Cloud Workloads and the six pillars to Architecture Ledger decisions; review findings as evidence | Candidate alignment; detailed crosswalk to Cloud Foundations, Cloud Workloads and relevant Lenses requires practitioner review |
| ITIL — PeopleCert / AXELOS framework lineage | Service models, service dependencies, configuration descriptions | Candidate mapping |
| COBIT — ISACA | Governance responsibilities, ownership, classification, control requirements, assurance evidence | Candidate mapping |
| DAMA-DMBOK — DAMA International | Data types (master, reference, transactional, metadata) for the information scope classification; definitions, ownership, lineage and access contracts | Candidate mapping; detailed scope crosswalk required |
| ISO/IEC 42001 | AI governance context, responsibilities, risk and control records, evidence | Candidate mapping |
| ISO/IEC 27001 | Security policies, control applicability, ownership, exceptions, evidence | Candidate mapping |
| BIZBOK and business architecture practices — Business Architecture Guild | Business-domain context: capabilities, value streams, organization, information | Candidate mapping |
| Agile and Scrum practices | Touchpoints for context changes, CHIs and delivery evidence ([agile-delivery.md](../framework/agile-delivery.md)) | Relationship described; implementation patterns remain open |

## Adding a record

Open a pull request that adds a record with all eight fields. A mapping must compare meaning, purpose, scope, authority, lifecycle, inputs, outputs and accountability, and must state partial matches and non-equivalences (section 4.3). Record the source edition or version reviewed.
