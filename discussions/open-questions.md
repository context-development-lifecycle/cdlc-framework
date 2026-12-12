# Open questions

Version 0.1.0 is published with three questions deliberately left open. They are substantive questions, not requests for endorsement: the proposal will change according to the answers. Each has a thread in the repository's Discussions.

## 1. Context ontology

**Are Business, Data, Application and Technology the right top-level domains? Are additional or different classifications needed?**

The manifesto adopts four domains as an initial classification, drawing on established Enterprise Architecture practice ([framework/organizational-context.md](../framework/organizational-context.md)). It treats security, access control, risk, compliance and resilience as concerns that cut across the domains rather than domains of their own. Its completeness, its boundaries and its relationship to existing Enterprise Architecture taxonomies are open.

## 2. Intent model

**Are Does, Should, Can and Wants sufficient to describe the different states and expressions of organizational context?**

The manifesto reads context within each domain along four dimensions: what exists today, what is approved, what is possible or permitted, and what stakeholders want ([framework/intent-classification.md](../framework/intent-classification.md)). Only Should is approved intent. Whether four dimensions are enough, and whether they are the right four, is open.

## 3. Lifecycle architecture

**Are Change Intentions, separate Context Ledger Repositories and an inference layer the right mechanisms for governing and delivering context across the SDLC?**

The manifesto proposes that governed context changes only through a Change Intention ([framework/change-intention.md](../framework/change-intention.md)), is recorded in three separate CLRs ([framework/three-ledgers.md](../framework/three-ledgers.md)), and is made usable by an inference layer ([framework/inference-layer.md](../framework/inference-layer.md)). Whether these are the right mechanisms, and whether they are the right boundaries between them, is open.
