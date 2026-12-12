# The inference layer

> **Proposal v0.1.0.** This document starts as section 7 of the [manifesto](../MANIFESTO.md), word for word. It is where this part of the framework will be developed in detail. Changes go through a pull request; see [CONTRIBUTING.md](../CONTRIBUTING.md).

## 7. The role of the inference layer

Storing organizational context in governed repositories is necessary, but storage alone does not make that context useful to people and agents.

The context must be interpreted, related, discovered and assembled according to the needs of a particular activity.

The inference layer provides this capability.

It operates across the CLRs to make organizational context discoverable and actionable.

Its responsibilities include:

- **Context discovery:** Finding relevant records and relationships for a particular query or engineering activity.
- **Relationship interpretation:** Understanding how business, information, application and technology context relate.
- **Impact analysis:** Identifying the context and systems affected by a proposed change.
- **Conflict analysis:** Evaluating proposed changes against approved policies, constraints and architectural decisions.
- **Context assembly:** Providing appropriately scoped context to people, agents and engineering systems.
- **Conformance assessment:** Evaluating realized implementation against approved architectural intent.
- **Drift detection:** Identifying divergence between approved and realized states.

The inference layer may combine deterministic analysis, graph-based relationships, program analysis and carefully bounded model reasoning.

Its results should be explainable and traceable to the underlying governed context.

The inference layer does not replace the CLR as the source of governed records. Nor does it replace human authority over organizational decisions.

It makes the organization's governed context usable at the pace and scale required by agent-enabled development.
