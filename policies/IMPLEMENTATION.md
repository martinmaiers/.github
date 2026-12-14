# HFX ecosystem licensing implementation requirements

| Field | Value |
|---|---|
| Companion to | [SIP Open Science and Licensing Policy](LICENSING.md) (1.0-draft) |
| Status | **Proposed. Not approved. Not in force.** |
| Tracking | [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2) |

This document describes how the proposed policy could be put into practice. It is a set of requirements for the owners of each repository to review. It does not change any code, schema or license. Each section lists the issue where the work is tracked. Work happens in the owning repository, through that repository's normal review.

Requirement wording: "should" is a recommendation to the repository owners. Nothing here is a legal requirement.

## 1. HFX specification (`hfx`)

Tracking: [`hfx#12`](https://github.com/societyforimmunepolymorphism/hfx/issues/12). This repository does not modify the HFX schema.

First step: review the current schema against the limitations listed in [ASSESSMENT.md section 4](ASSESSMENT.md#4-hfx-schema-current-license-support). Then propose changes in `hfx`.

Requirements the HFX specification should be able to express:

| # | Requirement |
|---|---|
| H1 | Machine-readable dataset license. |
| H2 | Standardized SPDX identifiers where one applies. |
| H3 | A persistent link to the full license terms. |
| H4 | Custom institutional licenses: a name, a link to the terms, and a description, with no SPDX identifier. |
| H5 | The dataset license kept distinct from the metadata license where they differ. |
| H6 | A way to say that a license is absent or unresolved, distinct from an omitted field. |
| H7 | Attribution text and rights holder, so that attribution survives re-publication. |
| H8 | Access conditions, separate from license conditions. |

Process notes for the schema review:

- Any change goes through the HFX versioning process and stays backward compatible with released files where possible.
- Prefer extending the existing `license` object over adding parallel fields.
- Consider whether `hfx-tools` and PHYCUS can ignore new optional fields safely.

## 2. HFX-tools (`hfx-tools`)

Tracking: [`hfx-tools#25`](https://github.com/societyforimmunepolymorphism/hfx-tools/issues/25).

| # | Requirement |
|---|---|
| T1 | Inspect and report dataset licenses: SPDX identifier, name, link, and whether the license is missing or unrecognized. |
| T2 | Preserve source licenses during transformations (reduce, marginalize, convert, pack). |
| T3 | Maintain transformation provenance: source identifier, source license, operation, tool and version, date. |
| T4 | Flag potentially incompatible licenses, for example combining datasets whose terms conflict. |
| T5 | Never relicense a derived resource silently. A derived output carries the source license unless the user supplies a different one with an explicit statement that they hold the right. |
| T6 | Warn when redistribution may need additional permission, for example derived output from a source with NoDerivatives or NonCommercial terms. |
| T7 | Keep licensing checks separate from scientific validity checks, with separate commands or report sections and separate exit codes. A dataset can be scientifically valid and not publishable, or the reverse. |
| T8 | Word results as warnings with the rule that triggered them. Do not state legal conclusions. |
| T9 | Check consistency between the license in the HFX metadata and the license in the Zenodo release configuration before publication. |

Suggested warning text pattern: "Source license is CC-BY-NC-ND-4.0. Publishing this derived file may need permission from the rights holder. Review the license terms."

## 3. HFX Submit (`hfx-submit`)

Tracking: [`hfx-submit#30`](https://github.com/societyforimmunepolymorphism/hfx-submit/issues/30) (reused). Related: the existing human-authorization design in `hfx-submit` `docs/state-machine.md`.

These are design requirements for the future submission wizard.

| # | Requirement |
|---|---|
| S1 | Guided license selection. |
| S2 | Recommend CC BY 4.0 and CC0 for scientific datasets, with the reasons. |
| S3 | Explain the implications of alternative licenses, including NonCommercial and NoDerivatives effects (policy section 5.2). |
| S4 | Allow institutionally required licenses, including custom licenses with a link and description. |
| S5 | Capture the contributor's explicit confirmation that they hold the authority to license the resource. |
| S6 | Capture permission to index and publicly display descriptive metadata. |
| S7 | Record in the submission audit trail: selected license, license text or link, timestamp and authorizing user. |
| S8 | Confirm the license before any irreversible publication. |
| S9 | Treat a missing license as blocking: the submission cannot reach publication until resolved. |

AI agents must not independently choose or change the license of third-party scientific data without appropriate authorization. An agent may list options. Only a human session records authorization, consistent with the existing `hfx-submit` design.

## 4. PHYCUS (`phycus`)

Tracking: [`phycus#13`](https://github.com/societyforimmunepolymorphism/phycus/issues/13). Related: [`phycus#4`](https://github.com/societyforimmunepolymorphism/phycus/issues/4) (catalog data model).

| # | Requirement |
|---|---|
| P1 | Display each dataset's license prominently. |
| P2 | Support filtering by license. |
| P3 | Explain reuse restrictions in plain language next to the license. |
| P4 | Link to the authoritative license terms. |
| P5 | Include license information in machine-readable catalog outputs (`catalog.json`). |
| P6 | Distinguish open datasets from datasets with additional reuse restrictions, using the wording rule in policy section 5.3. |
| P7 | Preserve original attribution and provenance. |
| P8 | Show a clear label when a dataset has no license information. |

Separately, the license of the PHYCUS software itself is unresolved. See [`phycus#12`](https://github.com/societyforimmunepolymorphism/phycus/issues/12).

## 5. Zenodo

Use the existing SIP community: <https://zenodo.org/communities/sip>.

| # | Requirement |
|---|---|
| Z1 | The Zenodo record license matches the license in the HFX metadata. |
| Z2 | Detect inconsistencies before publication and stop for a human decision. |
| Z3 | Never automatically change the license of an existing Zenodo record. A license change on a published record is a human decision by the rights holder. |
| Z4 | Publish to the SIP community. |
| Z5 | Map license identifiers to Zenodo's identifiers. Zenodo uses lowercase ids (for example `cc-by-nc-nd-4.0`). Treat the mapping as a table with a failure case for unknown values. |

## 6. Order of work

The proposed order, subject to existing backlog and dependencies:

1. Board decision on the policy ([`.github#3`](https://github.com/societyforimmunepolymorphism/.github/issues/3)).
2. Resolve PHYCUS software license ([`phycus#12`](https://github.com/societyforimmunepolymorphism/phycus/issues/12)). Independent of step 1.
3. HFX schema review ([`hfx#12`](https://github.com/societyforimmunepolymorphism/hfx/issues/12)).
4. HFX-tools license preservation and reporting ([`hfx-tools#25`](https://github.com/societyforimmunepolymorphism/hfx-tools/issues/25)).
5. HFX Submit license step ([`hfx-submit#30`](https://github.com/societyforimmunepolymorphism/hfx-submit/issues/30)) and PHYCUS display ([`phycus#13`](https://github.com/societyforimmunepolymorphism/phycus/issues/13)).

The R1 reference data publication must not depend on this work, consistent with the existing project plan.
