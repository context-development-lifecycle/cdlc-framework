# Changelog

Versions follow the policy in [GOVERNANCE.md](GOVERNANCE.md).

## 0.2.5 — 14 December 2026

Proposal draft, open for industry, academic and practitioner review.

> Establishes an explicit boundary between governed organizational context and enterprise operational data; introduces a multi-dimensional information classification and a three-plane logical architecture for context, operational data access and query orchestration. Expands framework crosswalks to clarify alignment with TOGAF, Zachman, DAMA-DMBOK, COBIT, ITIL and the AWS Well-Architected Framework.

- **Definition.** CDLC is defined as an emerging organizational discipline supported by a proposed context information infrastructure ([framework/lifecycle.md](framework/lifecycle.md), section 3.1).
- **Problem domain.** Organizational context as a third dimension beside operational and analytical data; the information scope classification (governed context, external operational data, contextual references and access metadata, query-time operational data); four classification dimensions; the six interrogatives credited to the Zachman Framework; Does, Should, Can and Wants as a third axis ([framework/problem-domain.md](framework/problem-domain.md)).
- **Lifecycle.** Eight stages, each with inputs and outputs: Identify and scope; Originate and acquire; Classify and structure; Evaluate and reconcile; Approve and establish authority; Record and maintain; Interpret and disseminate; Observe, assure and improve.
- **Change Intention.** Candidate CHI states; a code change, test result, telemetry event or audit finding is not automatically a CHI ([framework/change-intention.md](framework/change-intention.md)); when a CHI is required in delivery work ([framework/agile-delivery.md](framework/agile-delivery.md)).
- **Related disciplines.** Enterprise architecture, candidate mappings to TOGAF, Zachman, AWS Well-Architected, ITIL, COBIT, DAMA-DMBOK, ISO/IEC 42001, ISO/IEC 27001, BIZBOK and Agile practices, and the relationship to ADLC ([framework/related-disciplines.md](framework/related-disciplines.md)).
- **Concept lineage.** Rules for attribution and crosswalks, five relationship types, a register and references ([lineage/](lineage/)).
- **New documents:** CDLC and Agile delivery, solution architecture (capability domains and the three-plane logical architecture), capability maturity model, solution landscape, glossary, participation and community channels.
- **Revised documents:** CDLC and SDLC, the three ledgers (the Code Ledger is populated through implementation records and automated or human-verified evidence), inference, context services and MCP.
- **Governance:** section 13 (current status, decision principles, vendor neutrality, Draft, Candidate and Ratified version statuses, sponsorship).
- **Open questions:** seven groups of questions and the list of proposals requiring community validation ([discussions/open-questions.md](discussions/open-questions.md)).
- **Website:** the editorial direction, Home, site navigation and implementation notes are kept in [website/content-proposal.md](website/content-proposal.md).
- **Removed:** framework/organizational-context.md, framework/intent-classification.md and framework/context-ledger-repository.md (their content is now in problem-domain.md and three-ledgers.md), and diagrams/cdlc-lifecycle.svg (it showed the 0.1.0 relationship, not the eight-stage lifecycle).

The [manifesto](MANIFESTO.md) is unchanged and remains at 0.1.0.

## 0.1.0 — December 2026

Initial proposal.

- The [manifesto](MANIFESTO.md), including the definition of CDLC, four context domains, four intent dimensions, the Change Intention, Context Ledger Repositories, the three ledgers, the inference layer, the relationship to the SDLC and ten principles.
- One framework document per part of the framework, each starting from the corresponding section of the manifesto.
- Three open questions: context ontology, intent model and lifecycle architecture.
- Provisional, open stewardship model (GOVERNANCE.md) and a CC BY 4.0 licence for the written framework content.
