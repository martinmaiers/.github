# SIP policies

This directory holds proposed policies of the Society for Immune Polymorphism (SIP) and the documents that support them.

**Every policy here is a proposal until the register below records a Board approval.** A proposal is a recommendation. It is not a decision of SIP, and nobody is bound by it.

## Register

| Document | Version | Status | Owner | Approval authority | Approved | Tracking |
|---|---|---|---|---|---|---|
| [LICENSING.md](LICENSING.md) Open Science and Licensing Policy | 1.0-draft | **Proposed for SIP Board approval** | SIP web committee chair (LICENSING only) | SIP Board of Directors | not approved | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |
| [IMPLEMENTATION.md](IMPLEMENTATION.md) HFX ecosystem licensing implementation requirements | 1.0-draft | Supporting document for LICENSING.md | n/a | n/a | not approved | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |
| [ASSESSMENT.md](ASSESSMENT.md) Current repository licensing assessment | 2026-12-14 snapshot | Factual record, not a policy | n/a | n/a | n/a | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |
| [DATA_CURATION.md](DATA_CURATION.md) Scientific data curation and acceptance | 1.0-draft | **Proposed for SIP Board approval** | not assigned | SIP Board of Directors | not approved | [`.github#5`](https://github.com/societyforimmunepolymorphism/.github/issues/5) |
| [DCO.md](../DCO.md) Developer Certificate of Origin and sign-off procedure (with [`dco.yml`](../.github/workflows/dco.yml), not enabled anywhere) | 1.0-draft | **Proposed for SIP Board approval** | not assigned | SIP Board of Directors | not approved | [`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4) |
| [GOVERNANCE.md](GOVERNANCE.md) Software project governance and maintainership | none | **Not drafted.** Placeholder | not assigned | SIP Board of Directors | no | [`.github#6`](https://github.com/societyforimmunepolymorphism/.github/issues/6) |
| [SECURITY.md](SECURITY.md) Security and vulnerability disclosure | none | **Not drafted.** Placeholder | not assigned | SIP Board of Directors | no | see [ROADMAP.md](ROADMAP.md) |
| [BOARD_SUMMARY.md](BOARD_SUMMARY.md) Summary for the SIP Board | 1.0-draft | Briefing for LICENSING.md | n/a | n/a | n/a | [`.github#3`](https://github.com/societyforimmunepolymorphism/.github/issues/3) |
| [ROADMAP.md](ROADMAP.md) Proposed governance roadmap | 1.0-draft | Proposal for Board consideration | not assigned | SIP Board of Directors | no | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |

Placeholders contain no rules. A policy marked Proposed is a draft for review and carries no force. They exist so that links in the proposed structure resolve and so that each future policy has a home and an issue.

## Lifecycle

| Status | Meaning |
|---|---|
| Proposed | Drafted for review. Not in force. |
| Approved | The SIP Board approved it and the decision is recorded here with a link to the record (minutes, signed-off pull request or dated message). |
| Superseded | Replaced by a newer approved version. Kept for history. |
| Retired | No longer applies, with no replacement. |

Rules:

- A policy moves to Approved only through a documented Board decision. Drafts are written by people or AI agents. Humans approve.
- Each policy starts with a header block: version, status, scope, approval authority, approval date, last review, next review.
- Policies never contain credentials, tokens or private keys.
- A policy states which parts are recommendations and which are legal requirements that already exist elsewhere.

## Purpose of the `.github` repository

GitHub treats a public repository named `.github` in an organization as a source of default files and as the home of the organization profile. SIP uses it for two things:

1. The public organization profile, in [`profile/README.md`](../profile/README.md).
2. Shared community health files and the policy documents in this directory.

## What GitHub applies automatically, and what needs a link

Source: GitHub Docs, [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file), read 2026-12-14.

GitHub uses a file from this repository for any SIP repository that does not have its own file of that type. A repository's own file wins.

| File | Applied to repositories automatically | Notes |
|---|---|---|
| `CONTRIBUTING.md` | Yes | Shown when someone opens an issue or pull request in a repository without its own |
| `CODE_OF_CONDUCT.md` | Yes | Supported by GitHub. Not yet adopted by SIP: see the placeholder |
| `SECURITY.md` | Yes, **if placed at the root, in `.github/` or in `docs/`** | `policies/SECURITY.md` is a placeholder in a subfolder and is **not** applied |
| `SUPPORT.md` | Yes | Not present |
| `ACCESSIBILITY.md`, `FUNDING.yml` | Yes | Not present |
| Issue and pull request templates, `config.yml` | Yes. A repository with its own valid templates ignores the defaults | Not present |
| Discussion category forms, `VULNERABILITY_REPORT.yml` | Yes | Not present |
| `LICENSE` | **No.** GitHub does not supply a default license file | Each repository needs its own `LICENSE` |
| Everything in `policies/`, `LICENSING.md`, `GOVERNANCE.md`, `DATA_CURATION.md` | **No** | `GOVERNANCE.md` is not a supported default file. Repositories must link to these documents explicitly |
| `profile/README.md` | Shown on the organization page | Not a repository default |

Consequences:

- The shared `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` reach repositories without their own copies. Repositories that have their own `CONTRIBUTING.md` should link to the shared one instead of repeating it.
- Policies in `policies/` reach contributors only if repository README or `CONTRIBUTING.md` files link to them. Linking is a separate change in each repository and is not part of this work.
- A root `SECURITY.md` would reach every repository at once. It is deliberately not added, because SIP has not approved a security policy.

## Proposed governance documents

See [ROADMAP.md](ROADMAP.md) for the full list with purposes and proposed priorities.
