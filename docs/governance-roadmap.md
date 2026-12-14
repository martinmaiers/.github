# SIP governance roadmap

Status: proposed. Order and dates are recommendations. SIP leadership decides.
Goal: G7, Scientific Adoption and Sustainability, on the
[project board](https://github.com/orgs/societyforimmunepolymorphism/projects/1).

## R2 Standardized Submission Process

| Item | Why now | Depends on |
|---|---|---|
| Open Science and Licensing Policy (drafted) | Submission must record a license and rights | Leadership decision, NMDP questions |
| Shared `CONTRIBUTING.md` (drafted) | Outside contributors need one guide | None |
| Policy register (drafted) | Shows what is approved | None |
| Scientific Data Curation Policy | Defines what curators accept and what acceptance means | Licensing policy |
| Licensing implementation in `hfx`, `hfx-tools`, `hfx-submit`, `phycus` | Makes the policy real | Policy approval |
| Responsible AI contribution guidelines | Many agents already work in these repos | None |
| Security and vulnerability disclosure policy | `hfx-submit` handles tokens | `hfx-submit` secrets policy (PR #58) |

## R3

| Item | Why |
|---|---|
| Data privacy and confidentiality policy | Submissions may include cohort data |
| Release management policy | Several repos release on their own |
| Code of conduct | Needed before wider outreach |

## R4

| Item | Why |
|---|---|
| Infrastructure administration and succession | Service owners by role: GitHub, Zenodo, AWS, DNS, OAuth apps, GitHub Apps |
| Backup, recovery and credential rotation runbooks | Follows the Lightsail deployment |
| Cost transparency | Hosting costs need an owner |

## R5

| Item | Why |
|---|---|
| Long-term sustainability and archival plan | Funding, maintainers, preservation |
| Annual policy review cycle | Keeps the register current |
| Governance charter for new initiatives | SIP will host more than HFX |

## Decisions needed from people

1. Confirm the approval authority. The owner is the SIP web committee chair.
2. Confirm with NMDP: CC-BY-NC-ND-4.0 for the NMDP data, including the NoDerivatives question. Apache-2.0 for PHYCUS code is confirmed by the repository creator.
3. Confirm DCO or CLA.
