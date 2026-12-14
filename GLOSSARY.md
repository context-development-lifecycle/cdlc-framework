# Glossary

> **Proposal draft v0.2.5 — subject to change.** Section 17 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](CONTRIBUTING.md).

**Agent:** A software system that can use models, tools or services to pursue a task within a defined scope.

**Approved intent:** Organizational intent that has passed the applicable authority and approval process and is part of the applicable governed baseline.

**Architecture Ledger:** The proposed CLR that records approved design and relationships across organizational architecture domains.

**Change Intention (CHI):** A formal proposal to change governed organizational context.

**Code Ledger:** The proposed CLR that records implementation metadata and evidence of realization, conformance and observed state.

**Context:** Governed information describing organizational identity, meaning, intent, structure, capabilities, architecture, decisions, policies, constraints, responsibilities and relationships. It may reference operational data assets and their authoritative sources, but does not include the underlying operational business records by default.

**Context Development Lifecycle (CDLC):** An emerging organizational discipline, supported by a proposed context information infrastructure, for developing, governing and maintaining organizational context throughout its lifecycle. Organizational context describes the enterprise and its intent; it is not a repository for enterprise operational records.

**Context information infrastructure:** The proposed logical architecture and supporting capabilities through which organizational context is modelled, governed, preserved, interpreted, resolved and delivered to authorized consumers.

**Concept lineage record:** A maintained record identifying the originating source of a concept used by CDLC, the relationship between the source and CDLC treatment, semantic differences, attribution, interoperability mapping, version and review status.

**Crosswalk:** A documented mapping between concepts, terms, records, roles, activities or lifecycle elements in CDLC and those in another framework or standard. A crosswalk records partial matches and non-equivalences; it does not presume that similarly named concepts are identical.

**Context Ledger Repository (CLR):** A governed, versioned repository for records within a defined context ledger.

**Context retrieval:** Selection and delivery of context relevant to a consumer, task or decision, subject to authority, applicability and access controls.

**Inference layer:** Capabilities that interpret governed context and relationships to identify relevance, dependencies, conflicts, impacts and conformance.

**Organizational context:** Governed information describing organizational identity, meaning, intent, structure, capabilities, architecture, decisions, policies, constraints, responsibilities and relationships. It may describe operational data assets and reference their sources, but does not include the underlying operational business records by default.

**Operational data:** Business records and events created or maintained by systems that execute or record business operations, such as customer profiles, account balances, payments, orders and invoices. These remain under the authority of their respective source systems.

**Contextual reference and access metadata:** Context-bearing information that identifies or describes an external data asset or its access mechanism, such as a source-system identifier, schema, API contract, data owner, classification, lineage or access requirement. It does not include the operational records themselves.

**Contextualized query:** A task or query that combines relevant CDLC-governed context with operational data retrieved at runtime from authoritative source systems under their access controls. The retrieved records do not thereby become CLR content.

**Information scope classification:** The proposed CDLC approach of classifying information by subject/domain, information type, representation level, and authority/lifecycle state. These dimensions are complementary and do not independently determine repository placement.

**Steering Ledger:** The proposed CLR that records policies, principles, standards, constraints and other forms of organizational steering intent.

**Observed state:** Information or evidence about what currently exists or occurs. It is not automatically approved intent.

**Governed baseline:** The approved version of context that applies to a defined scope and point in time, subject to the organization's governance rules.

**MCP:** Model Context Protocol, a protocol for connecting AI applications to external tools and context sources. It may provide an interface to CDLC services but does not define CDLC governance or context semantics.
