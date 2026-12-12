# Intent classification: Does, Should, Can, Wants

> **Proposal v0.1.0.** This document starts as section 2.2 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 2.2 Different dimensions of organizational context

Within each domain, organizational context can be understood through four different dimensions:

**Does — What exists or happens today?**

The current or observed state of the organization, its systems, processes, capabilities and operations.

**Should — What is expected or approved?**

The intended state established through organizational decisions, requirements, policies, architectural decisions and governance.

**Can — What is possible or permitted?**

The capabilities, permissions, resources and constraints that determine what the organization or its systems can do.

**Wants — What stakeholders desire or aspire to achieve?**

The objectives, expectations, proposed changes and desired future states expressed by different stakeholders.

These dimensions are related, but they are not interchangeable.

What an organization does today may not conform to what it has approved. What it can do does not necessarily mean it should do it. What stakeholders want does not automatically become approved organizational intent.

Consider a payment platform:

- It does process payments today.
- It should enforce approved authorization and fraud controls.
- It can support additional payment methods with its existing capabilities.
- Its stakeholders want to introduce new payment experiences.

These are different expressions of context. They have different origins, authorities and implications.

CDLC must account for these differences rather than treating every discovered statement, document or stakeholder request as established organizational intent.
