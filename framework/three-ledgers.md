# The three ledgers

> **Proposal v0.1.0.** This document starts as section 6.1 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 6.1 The three ledgers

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
