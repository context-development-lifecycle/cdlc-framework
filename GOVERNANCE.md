# Governance

CDLC is developed in the open. This document says how decisions are made and how versions are numbered. It is itself part of the proposal and changes the same way as everything else: by a reviewed pull request.

## Principles

1. **Contributions are publicly reviewable.** Every change to the manifesto and the framework is made through a pull request that anyone can read and comment on.
2. **Changes to foundational definitions require explicit discussion and rationale.** The definition of CDLC, the context domains, the intent dimensions (Does, Should, Can, Wants), Change Intentions, Context Ledger Repositories, the three ledgers and the inference layer are foundational. A change to any of them starts as a Discussion, and the pull request that makes it links to that Discussion and records its rationale in [discussions/design-decisions.md](discussions/design-decisions.md).
3. **No single vendor is the sole authority on the framework.** CDLC is supported by rkito Technologies Inc., and that support is stated openly. The framework does not depend on any product, and no vendor's terminology or implementation is treated as the definition of CDLC.

## Maintainers

Maintainers review and merge pull requests, keep Discussions and Issues in order, and prepare releases. They are listed in the repository's settings and in the GitHub organization. Maintainers act on the outcome of discussion; they do not settle foundational questions on their own.

## Versioning

The proposal is versioned as a whole. Each version is published as a GitHub Release and recorded in [CHANGELOG.md](CHANGELOG.md).

| Version | Meaning |
|---|---|
| 0.1.0 | Initial proposal |
| 0.2.0 | Significant conceptual refinements |
| 0.3.0 | Refined terminology and lifecycle model |
| 0.9.0 | Candidate for broader review |
| 1.0.0 | First stable framework specification |

Between these milestones, corrections and clarifications that change no concept are released as patch versions (0.1.1, 0.1.2 and so on).

## Licence

Documentation is licensed under CC BY 4.0 (see [LICENSE](LICENSE)). A reference implementation, if one is published, will carry a separate software licence.
