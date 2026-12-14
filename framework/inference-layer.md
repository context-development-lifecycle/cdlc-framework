# Inference, context services and MCP

> **Proposal draft v0.2.5 — subject to change.** Section 9 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 9.1 The inference layer

The inference layer interprets governed context preserved in the CLRs. Its responsibilities may include identifying relevant context for a question, task or change; traversing relationships across ledgers; determining applicable policies, standards and architecture constraints; identifying dependencies and affected context; detecting conflicts, gaps, stale records and inconsistencies; assessing proposed changes against approved baselines; comparing implementation evidence with approved intent; and assembling an explainable contextual view for a human or agent.

The inference layer may combine deterministic rules, graph algorithms, semantic search, program analysis and AI-based reasoning. The appropriate technique depends on the question and assurance required.

Inference results must not silently become authoritative records. The system should preserve the distinction between an observed fact, a derived conclusion, a recommendation and an approved decision.

## 9.2 Context retrieval is not just search

A context service should do more than return documents that resemble a query. A useful contextual response may need to establish which records are relevant and authoritative; which version or baseline applies; whether the consumer is authorized; which relationships and dependencies matter; whether conflicting or superseded context exists; what evidence supports the response; and what uncertainty or limitation remains.

Retrieval is an outcome of modelling, governance, inference and access control, not a substitute for them.

## 9.3 MCP and agent interoperability

The Model Context Protocol (MCP) is a protocol through which AI applications can connect to external tools and context sources. In a CDLC implementation, MCP can provide an interface through which compatible agents discover and invoke context services or approved operations.

MCP does not define the organization's context model, authority structure, approval lifecycle, repository semantics or inference logic. Those responsibilities belong to the CDLC implementation and its underlying services.

A possible interaction pattern:

1. An agent requests context for a task.
2. An MCP server exposes an authorized context-service operation.
3. The service identifies the agent, task and applicable access policy.
4. The inference layer locates and evaluates relevant governed records.
5. The retrieval service assembles an appropriate contextual response.
6. The response includes references, version and provenance information where supported.
7. The agent uses the information within its authorized scope.
8. Any proposed change to governed context is submitted through the appropriate Change Intention workflow.

MCP is one possible interoperability mechanism. CDLC should not require MCP as its only interface. APIs, event interfaces, user interfaces and other protocols may also be appropriate.

## 9.4 Architectural responsibilities

| Element | Responsibility | Does not, by itself, provide |
|---|---|---|
| CLR | Authoritative, governed context records and history | Semantic interpretation or agent orchestration |
| Graph or document database | Persistence and query mechanisms | Organizational authority or lifecycle governance |
| Inference layer | Interpretation, relationship analysis and evaluation | Approval authority or authoritative recordkeeping |
| Retrieval service | Context selection and delivery | Proof that retrieved content is approved |
| MCP server | Protocol interface to tools and context services | Context governance, inference or organizational policy |
| Agent or model | Performs reasoning or tasks within its configuration and permissions | Authority to approve organizational intent |
| CI/CD integration | Executes delivery checks and automation | The complete CDLC lifecycle |
