# SIP Open Science and Licensing Policy

| Field | Value |
|---|---|
| Version | 0.1.0 |
| Status | **Proposed. Not approved. Not in force.** |
| Owner | SIP web committee chair (confirmed by the project lead) |
| Approval authority | Martin Maiers (named by himself; SIP leadership to ratify) |
| Approval date | none |
| Last review | none |
| Next review | proposed: 12 months after approval |
| Target release | R2, Standardized Submission Process |

This document is a draft recommendation. It is not legal advice. Questions
that need institutional or legal review are listed in section 8.

## 1. Purpose

Make SIP software, standards, documentation and data easy to reuse, cite and
trust, and make the license of every resource clear and consistent.

## 2. Scope

Applies to resources that SIP owns or hosts:

- Software in SIP repositories (`hfx`, `hfx-tools`, `hfx-submit`, `phycus`).
- Machine-readable standards (the HFX schema and specification).
- SIP-written documentation.
- Discovery metadata (catalog entries, dataset records).
- Synthetic test data.
- Scientific datasets deposited in the SIP Zenodo community or listed in PHYCUS.

It does not relicense anything. Third-party resources keep their own license
(section 6).

## 3. Proposed license defaults

| Resource | Proposed license |
|---|---|
| SIP software | Apache-2.0 |
| Machine-readable standards (HFX schema) | Apache-2.0 |
| SIP-owned scientific documentation | CC-BY-4.0 |
| Eligible discovery metadata | CC0-1.0 |
| Synthetic test data | CC0-1.0 |
| Scientific datasets | CC-BY-4.0 or CC0-1.0 encouraged |

Contributors may choose another license for their dataset where their
institution requires it. The submission records that choice and the curator
displays it. SIP does not change it.

"Eligible" discovery metadata means metadata whose rights holder allows CC0.
Metadata copied from a third party is not eligible unless that party allows it.

## 4. Principles

1. Every resource states its license in a machine-readable place.
2. One license per resource. Mixed resources list each part.
3. SIP never relicenses a resource without the written consent of its rights holders.
4. A license shown to the public must match the license in the source record.
5. A dataset submission needs a human to state the license and confirm they hold the rights to do so.
6. AI agents may suggest a license. They never choose one or confirm rights.

## 5. Where the license must appear

A resource is consistent when all of these agree:

| Place | Check |
|---|---|
| Repository `LICENSE` file | Full license text |
| Package metadata (`pyproject.toml`) | SPDX identifier |
| README | License section |
| HFX file metadata | License field, SPDX identifier |
| Zenodo record | License field |
| PHYCUS `catalog.json` entry | License and attribution shown to the user |

A mismatch is a defect. Open an issue in the repository that owns the wrong record.

## 6. Third-party and upstream resources

- Keep the original license and copyright notice of any source data or code.
- Record the source and its license in provenance metadata.
- Do not publish a derived dataset until the source license allows it.
- When the source license is unclear, stop and escalate (section 8).

## 7. Contributions

- Contributors keep their copyright and license their contribution under the repository license.
- Every pull request states that the contributor has the right to submit it.
- AI-assisted contributions follow the same rule. A named human is accountable for them.
- Whether SIP requires a DCO sign-off or a contributor license agreement is open (section 8).

## 8. Open questions for SIP leadership

| # | Question | Recommendation |
|---|---|---|
| 1 | Who is the policy owner and approval authority? | Owner confirmed as the SIP web committee chair. Martin Maiers states he is the approval authority. |
| 2 | Which license does PHYCUS code carry? | Apache-2.0, as the other repositories. Confirmed by the person who created the canonical `nmdp-bioinformatics/phycus` repository, who says the license was left out by mistake. No separate NMDP counsel review is recorded. |
| 3 | Which license does the NMDP US frequency data carry? | Direction received: CC-BY-NC-ND-4.0, to match the publication. See the note below. |
| 4 | DCO sign-off or CLA? | DCO. It adds less overhead for contributors. |
| 5 | Which legal entity holds copyright for SIP-authored work? | Ask SIP counsel. |

Adapted HFX archives built from the NMDP US data (trimmed or locus-reduced) carry the same CC-BY-NC-ND-4.0 license. Martin Maiers approved this as the NMDP data owner's representative on this date; the legal question below remains.

Directions marked "received" come from the project lead. They are not
approvals by SIP leadership.

**Note on question 3.** CC-BY-NC-ND-4.0 is outside the encouraged licenses in
section 3. Section 3 allows it as a contributor-selected license. Two points
need review by NMDP or SIP counsel, and this draft makes no determination:

- NoDerivatives may limit adapted forms, such as trimmed or locus-reduced HFX
  archives built from the data.
- NonCommercial limits reuse. The catalog and Zenodo record must show the
  license clearly, so users see it before they download.

The HFX archives, Zenodo record and PHYCUS entry for this dataset must all
carry the same license identifier.

## 9. Implementation requirements (draft)

Each item needs an issue in the owning repository and a decision on where it
sits on the [project board](https://github.com/orgs/societyforimmunepolymorphism/projects/1).

| Repository | Requirement |
|---|---|
| `hfx` | License field in the HFX metadata schema holds an SPDX identifier. Document it. |
| `hfx-tools` | Preserve source licenses. Carry the license into HFX output and Zenodo metadata. Add a validator check for matching licenses. |
| `hfx-submit` | The license and rights confirmation are a human step in the submission wizard, with an audit event. |
| `phycus` | Add an Apache-2.0 `LICENSE` file (question 2 is confirmed). Show license and attribution in the catalog. |
| `.github` | Add a shared `CONTRIBUTING.md` that states the contribution rule above. |

## 10. Review

Review at least once a year and when a new resource type or repository is added.
Record each review in the register.
