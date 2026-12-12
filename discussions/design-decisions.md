# Design decisions

The record of foundational decisions, with their rationale. Every change to a foundational definition adds an entry here (see [GOVERNANCE.md](../GOVERNANCE.md)). Entries are not deleted; a decision that is later reversed is marked as superseded and points to the entry that replaced it.

## 0.1.0

| # | Decision | Rationale | Status |
|---|---|---|---|
| 1 | Organizational context is classified into four domains: Business, Data and information, Application, and Technology. Security, risk, compliance and resilience cut across them. | Draws on established Enterprise Architecture practice. Adopted as a starting proposal. | Open question 1 |
| 2 | Context within each domain is read along four dimensions: Does, Should, Can and Wants. Only Should is approved intent. | What exists, what is approved, what is possible and what is wanted have different origins and authority, and must not be treated as interchangeable. | Open question 2 |
| 3 | Governed context changes only through a Change Intention (CHI), evaluated against the approved baseline. | A single, reviewable path makes every change traceable to a proposal, a review and an approval. | Open question 3 |
| 4 | Approval of organizational intent remains an accountable human decision. Agents and inference may support review but do not approve. | Approval is where an organization accepts accountability for a decision. | Principle 5 |
| 5 | Context is kept in three separate Context Ledger Repositories: the Steering ledger (intent as rules), the Architecture ledger (intent as design) and the Code ledger (evidence of realization). | The three kinds of context have distinct ownership, authority, access and governance. | Open question 3 |
| 6 | The Code ledger is populated by automated audits and evidence collection, never by a Change Intention. | It records what is realized, which is evidence, not intent. | Open question 3 |
| 7 | A CLR preserves records and their governance metadata but does not interpret them. Interpretation is the inference layer's responsibility. | Keeps the governed record separate from the reasoning that uses it, so results can be traced back to governed records. | Open question 3 |
| 8 | Written framework content (manifesto, framework documents, website text) is licensed under CC BY 4.0. A software reference implementation, if any, gets its own software licence. | Maximizes reuse of the framework content with attribution, while keeping software licensing a separate decision. | Decided |
| 9 | Governance starts as a provisional, open stewardship model: initial maintainers, open participation, transparent decisions. A broader governance body is introduced only when there is a sufficient community and a clear need. | The initiative should not imply a governance body that does not yet exist. | Decided |
