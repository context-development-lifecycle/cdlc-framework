# CDLC and SDLC

> **Proposal draft v0.2.5 — subject to change.** Section 5 of the CDLC proposal, version 0.2.5 (14 December 2026). Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 5.1 Complementary lifecycles

SDLC governs the development and evolution of software. CDLC governs the organizational context that informs and is affected by organizational activity, including software development. They are distinct but connected lifecycles. Neither is simply a phase within the other.

![CDLC and SDLC: inputs and outputs](../diagrams/cdlc-sdlc-relationship.svg)

## 5.2 SDLC-to-CDLC inputs

| SDLC activity | Potential input to CDLC |
|---|---|
| Planning and discovery | Business objectives, product intent, stakeholder needs, constraints and assumptions |
| Requirements | New or clarified business rules, requirements, quality attributes and acceptance expectations |
| Architecture and design | Architecture decisions, models, dependencies, patterns, risks and trade-offs |
| Development | Technical discoveries, implementation constraints, deviations, reusable patterns and proposed design changes |
| Testing and verification | Evidence of behaviour, unmet requirements, quality findings and control failures |
| Release and deployment | Actual configuration, deployment topology, version and release evidence |
| Operations and maintenance | Incidents, service performance, changes in operating conditions, technical debt and observed drift |

These inputs do not automatically become approved context. They are evaluated according to their nature, provenance, relevance and authority.

## 5.3 CDLC-to-SDLC outputs

| CDLC output | How SDLC uses it |
|---|---|
| Approved business and product intent | Guides planning, prioritization and requirements |
| Policies, standards and constraints | Defines applicable delivery and design boundaries |
| Architecture baselines and decisions | Guides solution design and implementation |
| Capability and dependency relationships | Supports impact analysis and change planning |
| Requirements and contextual rationale | Helps interpret requirements and acceptance criteria |
| Applicable security, risk and compliance context | Informs controls, design and verification |
| Context assembled for a task or agent | Provides relevant, authorized information to engineers and automated systems |
| Conformance and drift findings | Informs remediation, review and future planning |

## 5.4 Interaction model

```text
                 CONTEXT DEVELOPMENT LIFECYCLE
     Identify and scope → Originate and acquire
       → Classify and structure → Evaluate and reconcile
       → Approve and establish authority → Record and maintain
       → Interpret and disseminate → Observe, assure and improve
                    ↑                 ↓
                    │                 │
       Discoveries, evidence     Approved context,
       and proposed changes      decisions, constraints,
                    │            dependencies and guidance
                    │                 ↓
                 SOFTWARE DEVELOPMENT LIFECYCLE
     Planning and discovery → Requirements
       → Architecture and design → Development
       → Testing and verification → Release and deployment
       → Operations and maintenance
                    ↑                 │
                    └─────────────────┘
                  Operational and delivery feedback
```

The diagram represents continuous exchange, not a mandatory sequence. A CDLC change can affect several SDLC stages. An SDLC discovery can trigger review of context at any point.

## 5.5 Example: a change to payment authorization

An enterprise changes its policy for payment authorization.

1. A policy owner originates a proposed change to the authorization rule.
2. CDLC records the proposal, identifies the affected business capability, process, applications, data and controls, and evaluates the impact.
3. The accountable authority approves the organizational intent through the defined Change Intention process.
4. The approved context is recorded and made available to architecture and delivery teams.
5. SDLC planning and refinement identify the required product and engineering work.
6. Architecture and design assess affected components and interfaces.
7. Developers and agents receive the relevant approved policy, architecture constraints and dependencies.
8. Tests verify the implementation against the applicable requirements and approved intent.
9. Deployment and operational evidence is associated with the relevant implementation baseline.
10. CDLC assurance evaluates whether the observed implementation remains consistent with approved context.

If implementation reveals that the approved policy is incomplete or infeasible, the discovery is returned to CDLC for evaluation. Approved intent is not silently changed through an implementation decision.
