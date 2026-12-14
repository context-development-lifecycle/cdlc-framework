# Context Ledger Repositories and the three ledgers

> **Proposal draft v0.2.5 — subject to change.** Section 8 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 8.1 Context Ledger Repository

A Context Ledger Repository (CLR) is a governed, versioned repository for records within a defined context ledger. It preserves records and the governance metadata needed to establish identity, ownership, authority, state, provenance, relationships, history and access.

A CLR is not simply a document store or a database. It is a logical repository model with defined record and lifecycle semantics. It may be implemented using one or more underlying technologies.

The proposed model uses three separate CLRs.

## 8.2 Steering Ledger

The Steering Ledger records organizational intent in the form of rules, policies, principles, standards, constraints, approved patterns and other steering decisions.

It answers: **What governs or constrains the organization and its systems?**

Examples include business and technology policies; principles and standards; regulatory and control obligations; approved patterns and constraints; architecture decision rules; and machine-checkable governance lenses.

The Steering Ledger establishes the applicable rules against which architecture and implementation can be evaluated.

## 8.3 Architecture Ledger

The Architecture Ledger records the organization's approved design and the relationships between its business, information, application and technology elements.

It answers: **How is the organization structured and how are its capabilities and systems intended to work together?**

Examples include business capabilities and value streams; processes and business services; information concepts and data relationships; applications, application services and interfaces; technology components and dependencies; architecture decisions, views and baselines.

The Architecture Ledger is a living representation of approved architectural context, not merely a collection of architecture diagrams.

## 8.4 Code Ledger

The Code Ledger records implementation metadata and evidence about how software and systems are realized. It is not a repository for production customer records, transaction histories or other operational business data.

It answers: **What has been implemented, observed and verified?**

Examples include repository and component metadata; implementation-to-design relationships; build, test and deployment evidence; conformance and audit results; observed deviations and drift; version and release associations. Evidence should reference relevant external operational sources where necessary rather than copy their underlying business records into the Code Ledger.

The Code Ledger is evidence-oriented. It is not a third place to author organizational intent. It is populated through implementation records and automated or human-verified evidence. A finding in the Code Ledger may trigger a review or a Change Intention, but the finding itself is not a Change Intention.

## 8.5 Relationships between the ledgers

The three ledgers are distinct but connected:

- The Steering Ledger provides applicable intent and constraints.
- The Architecture Ledger expresses approved design in relation to that intent.
- The Code Ledger records evidence of implementation and observed behaviour in relation to approved design and steering context.

A change in one ledger may require evaluation of related records in the others. The direction and authority of a change must be explicit; an implementation change does not automatically rewrite approved architecture or policy.
