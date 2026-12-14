# Governance

> **Proposal draft v0.2.5 — subject to change.** Section 13 of the CDLC proposal, version 0.2.5 (14 December 2026), followed by the rules this repository applies to changes. This document is itself part of the proposal and changes the same way as everything else: openly, through a reviewed pull request.

## 13.1 Current status

CDLC is under provisional, open stewardship. The initial maintainers coordinate the repository, review contributions, maintain version history and facilitate public discussion. A broader governance body has not yet been established. The website must not imply otherwise.

## 13.2 Decision principles

- Decisions about the framework are discussed and recorded publicly.
- Proposals identify the problem, rationale, affected sections and expected consequences.
- Contributors may challenge assumptions and submit alternatives.
- Maintainers ensure process integrity and editorial consistency; they should not silently convert unresolved questions into settled policy.
- Material decisions and their rationale are recorded in the repository.
- Conflicts of interest and organizational affiliations are disclosed.
- Vendor participation does not confer control over the framework.
- The framework remains open to independent implementation.

## 13.3 Vendor neutrality

- No product is required to adopt CDLC.
- No single company should hold a majority of maintainer or governance seats once a broader governance structure is established.
- Vendor and employer affiliations are disclosed where relevant.
- Products and projects may be listed against capabilities, but listing does not imply endorsement or certification.
- Framework decisions are based on documented reasoning and open review.
- The framework may evolve independently of any one implementation or sponsor.

## 13.4 Version status

- **Draft:** Open for discussion and revision.
- **Candidate:** A proposed version considered sufficiently complete for structured review and validation.
- **Ratified:** A version accepted under the published governance process.

The criteria and authority for ratification must be defined before the first ratified release.

## 13.5 Sponsorship and support

The initiative was initiated with support from rkito Technologies Inc. This relationship should be disclosed. Support does not make CDLC a product specification or restrict independent participation and implementation. Additional sponsorship, if introduced, should be disclosed with the same transparency.

## Changes in this repository

### Foundational changes

Every change is made through a pull request that anyone can read and comment on. A change to a foundational part of the framework starts as a Discussion, and the pull request that makes it links to that Discussion and records the decision and its rationale in [discussions/design-decisions.md](discussions/design-decisions.md).

The foundational parts are: the definition of CDLC; the scope of organizational context and its boundary with operational data; the classification dimensions (subject domains, information type, representation level, authority and lifecycle state, descriptive perspectives, and Does, Should, Can and Wants); the lifecycle stages; the Change Intention; the Context Ledger Repositories and the three ledgers; the inference layer; the three-plane logical architecture; and the concept lineage rules.

### Maintainers

Maintainers review and merge pull requests, keep Discussions and Issues in order, and prepare releases. They are the members of the organization's maintainers team. Maintainers act on the outcome of open discussion; they do not settle foundational questions on their own.

### Versioning

The proposal is versioned as a whole. Each version is recorded in [CHANGELOG.md](CHANGELOG.md) and may be published as a GitHub Release. Until a version is accepted as a Candidate (section 13.4), every version is a Draft.

## Licence

The written framework content (the manifesto, the framework documents and the website's text) is licensed under CC BY 4.0 (see [LICENSE](LICENSE)). Any future software reference implementation will carry its own software licence.
