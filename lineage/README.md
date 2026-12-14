# Concept lineage, attribution and crosswalks

> **Proposal draft v0.2.5 — subject to change.** Section 4.3 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 4.3 Concept lineage, attribution and crosswalks

Every CDLC concept that is borrowed, adapted or intentionally aligned with an external framework must have an explicit lineage record. This record is part of the framework's documentation and change process, not merely an academic reference list.

A lineage record should identify:

1. **Source:** the framework, standard, body of practice, author or originating organization.
2. **Source location:** the named concept, model, practice, artifact or clause, with edition/version and a stable citation or URL where available.
3. **Relationship type:** whether CDLC adopts the concept, adapts it, maps to it, references it, or deliberately defines a distinct treatment.
4. **CDLC application:** the specific CDLC term, lifecycle activity, record type, capability, role or model that uses the concept.
5. **Semantic treatment:** what meaning is preserved, what has been extended or constrained, and what must not be inferred.
6. **Interoperability mapping:** corresponding terms, artifacts, relationships, lifecycle states or responsibilities in the source framework, including known gaps and non-equivalences.
7. **Attribution and rights:** required citation, copyright or trademark notice, licensing considerations and any restrictions on reproducing source material.
8. **Status and stewardship:** whether the mapping is proposed, reviewed, accepted or deprecated; who maintains it; and the source version against which it was checked.

Use the following relationship types consistently:

- **Adopted:** CDLC uses a concept with substantially the same meaning. The originating source is still credited.
- **Adapted:** CDLC changes or narrows the concept for its own scope. The source and the nature of the adaptation must be stated.
- **Mapped:** CDLC and the source framework have related concepts or artifacts, but neither is declared equivalent without analysis.
- **Referenced:** CDLC points to an external practice or source as relevant guidance without incorporating it as a CDLC requirement.
- **Distinct:** CDLC deliberately defines a separate concept or responsibility. The boundary and reason for the distinction should be documented where confusion is likely.

A mapping must not rely on similar names alone. It should compare meaning, purpose, scope, authority, lifecycle, inputs, outputs and accountability. Where a one-to-one correspondence does not exist, the crosswalk must say so. Many-to-one, one-to-many and partial mappings should be represented explicitly rather than forced into false equivalence.

Attribution should appear in three places:

- **At the point of use:** a concise note beside the borrowed or adapted concept in the framework text, model or diagram.
- **In the concept lineage register:** the detailed source, version, mapping, semantic differences and review status.
- **In references:** a stable bibliography of source publications and official framework documentation.

For example, the CDLC use of the six interrogatives is a partial concept reuse from the Zachman Framework. The source is credited where the interrogatives are introduced; the lineage register records that CDLC uses them as one classification axis and does not adopt the full Zachman matrix. For TOGAF, CDLC should create explicit crosswalks between relevant architecture content, governance and capability concepts and CDLC records or activities. The TOGAF ADM should not be presented as the CDLC lifecycle, and the CDLC lifecycle should not be presented as a replacement for the ADM.

This approach creates interoperability through semantic correspondence and traceability. It also creates synergies: practitioners can use existing methods and artifacts as inputs to CDLC, map governed context back to familiar architecture and governance views, and identify gaps without abandoning established practices.

Mappings are version-sensitive. A change in a source framework or a change in CDLC may invalidate a previous crosswalk. Each mapping must therefore identify the versions reviewed and be revisited when either side changes materially.

No mapping implies endorsement, partnership, certification equivalence, conformance or authorization to reproduce protected material. Trademarks and source materials remain the property of their respective owners. Any formal conformance claim requires a separately defined assessment process and appropriate authorization.

## In this folder

| File | Contents |
|---|---|
| [register.md](register.md) | The concept lineage register: one record per borrowed, adapted or aligned concept |
| [references.md](references.md) | Selected references and source attribution (section 22) |
