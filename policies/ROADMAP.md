# Proposed SIP governance roadmap

| Field | Value |
|---|---|
| Status | **Proposal for SIP Board consideration. Not approved.** |
| Goal | G7 Scientific adoption and sustainability, on the [project board](https://github.com/orgs/societyforimmunepolymorphism/projects/1) |
| Tracking | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |

Nothing here is a binding requirement. Priorities and timing are recommendations. The Board decides what to adopt and when. Release names refer to the ecosystem releases in Project 1 (R1 to R5), whose dates are provisional.

| # | Proposed policy | Purpose | Proposed priority | Suggested release | Status |
|---|---|---|---|---|---|
| 1 | Open Science and Licensing | Make the license of every SIP resource clear and consistent, and protect data owners' control | **High** | R2 | Drafted: [LICENSING.md](LICENSING.md) |
| 2 | Scientific data curation and acceptance | Define what curators accept, how they review, and how corrections and withdrawals work | **High** | R2 | Drafted, proposed: [DATA_CURATION.md](DATA_CURATION.md), [`.github#5`](https://github.com/societyforimmunepolymorphism/.github/issues/5) |
| 3 | Scientific provenance and reproducibility | Standard expectations for recording sources, methods, versions and checksums so results can be reproduced | **High** | R2 | Not started |
| 4 | Responsible AI-assisted development | Rules for AI tools in code, data and curation: accountability, confidentiality, review, license respect | **High** | R2 | Interim guidance in [CONTRIBUTING.md](../CONTRIBUTING.md) is a proposal only. Not started as a policy |
| 5 | Security and vulnerability disclosure | A private reporting route and response expectations, before the hosted submission service takes real users | **High** | R2 to R3 | Placeholder: [SECURITY.md](SECURITY.md) |
| 6 | Data privacy and confidentiality | Rules for handling submitted data, personal data, unpublished data and contributor information | **Medium-High** | R3 | Not started |
| 7 | Software project governance and maintainership | Maintainers, review and release authority, repository standards, archival | **Medium** | R3 | Placeholder: [GOVERNANCE.md](GOVERNANCE.md), [`.github#6`](https://github.com/societyforimmunepolymorphism/.github/issues/6) |
| 8 | Release management and long-term sustainability | Versioning, release approval, archival (for example DOI per release), funding and succession of maintainers | **Medium** | R4 to R5 | Not started |
| 9 | Infrastructure administration and succession | Role-based ownership of GitHub, Zenodo, hosting, DNS and credentials, with continuity if a person leaves | **Medium** | R4 | Not started |

Related decision points for the Board:

- Whether to adopt a code of conduct, and which. Placeholder: [`../CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md).
- Whether DCO sign-off is the contributor certification. Drafted as [DCO.md](../DCO.md), proposed ([`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4)).
- Naming a policy owner role and the approval record format.

Order rationale: licensing and curation come first because the submission workflow in R2 and R3 must record a license and an acceptance decision. Security and AI rules come before wider outside use. Privacy follows because submissions may grow beyond population-level frequencies. Release, sustainability and infrastructure policies matter most once the hosted service runs.

Issue creation for items 3, 4, 5, 6, 8 and 9 is deferred until the Board indicates which to pursue, to avoid growing the backlog with unapproved work.
