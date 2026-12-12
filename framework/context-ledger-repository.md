# Context Ledger Repository

> **Proposal v0.1.0.** This document starts as section 6 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 6. The Context Ledger Repository

A Context Ledger Repository (CLR) provides the governed record of a particular body of organizational context.

It is a versioned, machine-readable and content-agnostic repository of records, with support for baselines, controlled changes, ownership, access, lifecycle state, history and traceability.

The CLR is responsible for preserving records and their governance metadata. It does not independently interpret their meaning or determine relationships between them.

A CDLC implementation uses separate CLRs for different categories of context, reflecting their distinct governance requirements.
