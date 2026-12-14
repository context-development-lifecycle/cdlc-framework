# CDLC and Agile delivery

> **Proposal draft v0.2.5 — subject to change.** Section 6 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 6.1 CDLC does not replace Agile

Agile methods organize work into iterative cycles, emphasize feedback and support adaptation. CDLC governs organizational context and intent that may be created, changed or consumed during those cycles.

CDLC should be integrated into existing product and engineering workflows. It should not require a parallel lifecycle ceremony for every user story, defect or code change. The governing distinction is whether the work changes governed organizational context.

## 6.2 Where the lifecycles meet

| Agile activity | SDLC activity | CDLC interaction |
|---|---|---|
| Product discovery | Planning and requirements | Capture business objectives, stakeholder needs, assumptions and proposed context |
| Backlog creation | Requirements | Link backlog items to relevant approved intent, policies and architecture |
| Backlog refinement | Requirements and design | Identify context gaps, conflicts, dependencies and whether a CHI is needed |
| Sprint planning | Planning | Provide the team with applicable approved context and constraints |
| Design and technical refinement | Architecture and design | Assess architecture implications; record decisions and propose governed context changes where required |
| Development | Build | Deliver context to engineers and agents; capture discoveries that may require review |
| Code review | Verification | Assess implementation against relevant design intent and constraints |
| Testing | Verification | Produce evidence that may inform conformance and context assurance |
| Sprint review | Feedback | Identify changes in stakeholder intent, product assumptions or operating context |
| Retrospective | Process improvement | Identify recurring context failures and improvements to the CDLC operating model |
| Release and operations | Deployment and operation | Feed actual implementation and operational observations back into governed context |

## 6.3 When is a Change Intention required?

A CHI is required when a proposal changes governed organizational context. It is not required merely because a team changes code.

| Work item | CHI? | Reason |
|---|---|---|
| Fix a defect without changing approved behaviour or architecture | Normally no | Implementation correction within existing intent |
| Refactor an internal component within approved constraints | Normally no | No change to governed context, subject to local controls |
| Change an approved business rule | Yes | Changes organizational intent |
| Introduce a new system dependency or architectural pattern | Usually yes | May change governed architecture context |
| Update a policy or control | Yes | Changes governed policy context |
| Discover that an architecture record is inaccurate | Review required | Correcting the record may require a governed context change |
| Produce a test report or audit result | No, by itself | Evidence is not a proposed change to intent |
| Propose a new product capability | Depends | CHI is needed if it changes approved organizational context, not merely because a backlog item exists |

The organization should define thresholds and decision rights for different categories of change. CDLC should not add unnecessary approval overhead to routine delivery.

## 6.4 Integration principles

- Link backlog items to governing context where the relationship is material.
- Make relevant approved context available during refinement, design and implementation.
- Identify context changes early, before implementation makes them expensive to reverse.
- Use automated checks for machine-verifiable constraints.
- Route material changes in organizational intent through accountable approval.
- Capture implementation and operational evidence without confusing evidence with approved intent.
- Keep the authoritative context record separate from transient sprint artifacts.
- Make context updates part of normal work rather than a documentation exercise performed after delivery.
