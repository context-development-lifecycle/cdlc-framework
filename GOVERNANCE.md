# Governance

CDLC is an open initiative and a proposal draft. It is not a finalized or ratified standard. This document describes the provisional, open stewardship model under which it is developed for now. It is itself part of the proposal and changes the same way as everything else: openly, through a reviewed pull request.

## Provisional stewardship model

- **Initiation.** CDLC was initiated with support from rkito Technologies Inc. It is intended to be vendor-neutral.
- **Maintainers.** An initial group of maintainers oversees the repository, contributions, documentation and releases.
- **Open participation.** Anyone can take part in discussions, raise issues, propose changes and submit contributions.
- **Transparent decisions.** Changes to the framework are discussed openly. Material decisions and their rationale are documented in [discussions/design-decisions.md](discussions/design-decisions.md).
- **Evolving governance.** A broader governance or stewardship body is expected to emerge through community participation as the initiative develops. No such body exists yet. One will be introduced when there is a sufficient community and a clear need for it, and that change will itself be proposed and discussed in the open.

## Principles

1. **Contributions are publicly reviewable.** Every change to the manifesto and the framework is made through a pull request that anyone can read and comment on.
2. **Changes to foundational definitions require explicit discussion and rationale.** The definition of CDLC, the context domains, the intent dimensions (Does, Should, Can, Wants), Change Intentions, Context Ledger Repositories, the three ledgers and the inference layer are foundational. A change to any of them starts as a Discussion, and the pull request that makes it links to that Discussion and records its rationale in [discussions/design-decisions.md](discussions/design-decisions.md).
3. **No single vendor is the sole authority on the framework.** rkito's support is stated openly, and rkito implements the discipline in its own products. CDLC itself remains open to independent participation, interpretation and implementation, and no vendor's terminology or implementation is treated as the definition of CDLC.

## Maintainers

Maintainers review and merge pull requests, keep Discussions and Issues in order, and prepare releases. They are the members of the organization's maintainers team. Maintainers act on the outcome of open discussion; they do not settle foundational questions on their own.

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

The written framework content (the manifesto, the framework documents and the website's text) is licensed under CC BY 4.0 (see [LICENSE](LICENSE)). Any future software reference implementation will carry its own software licence.
