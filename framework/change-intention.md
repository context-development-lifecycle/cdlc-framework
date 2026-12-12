# Change Intention

> **Proposal v0.1.0.** This document starts as section 4 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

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
