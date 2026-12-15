# SIP Scientific Data Curation and Acceptance Policy

| Field | Value |
|---|---|
| Version | 1.0-draft |
| Status | **Proposed for SIP Board approval. Not approved. Not in force.** |
| Scope | Scientific datasets and their metadata offered to SIP-curated resources (the SIP Zenodo community, the PHYCUS catalog, HFX Submit) |
| Owner | not assigned |
| Approval authority | SIP Board of Directors |
| Approval date | none |
| Last review | none |
| Next review | 12 months after approval (section 15) |
| Builds on | [LICENSING.md](LICENSING.md) (1.0-draft, also proposed) |
| Tracking | [`.github#5`](https://github.com/societyforimmunepolymorphism/.github/issues/5) |

This document is a recommendation for the Board. Until the Board approves it and the approval is recorded in the [policy register](README.md#register), no one is bound by it. It does not change the license, access conditions or content of any existing resource.

It states procedures SIP proposes to adopt for its own curation work. It is not legal advice and does not interpret any license, privacy law or research-ethics rule. Where it says "must", it describes a rule SIP proposes for its own workflow. It adds no legal obligation beyond those that already apply. Legal and ethics questions go to SIP counsel and the institutions concerned.

## 1. Purpose and principles

Curators decide whether a dataset can be listed, hosted or published through a SIP workflow, record how they decided, and handle corrections.

- **Open as possible, owner in control.** Follows [LICENSING.md section 1](LICENSING.md#1-guiding-principle). The original data owner chooses the license.
- **Population-level only.** SIP-curated frequency data describes populations. It does not describe individuals.
- **Record, do not assert.** Curation records what a submitter states and what checks were run. It does not turn a claim into a verified fact.
- **Transparent decisions.** Every acceptance, rejection, correction and withdrawal leaves a dated record.
- **Humans decide.** Software and AI agents may check and draft. A named human curator records each decision.

## 2. Distinction between technical validation, curation and peer review

These are different activities with different meanings. Records and public wording must keep them apart.

| Activity | Who | Question it answers | What it does not establish |
|---|---|---|---|
| Technical validation | Software (for example `hfx-tools`, schema validators) or a person running it | Is the file well formed, internally consistent and complete against the format and the checks in section 8? | That the data are scientifically correct or the method suitable |
| Curation | A SIP curator | Does the submission meet the eligibility, metadata, licensing, provenance and authorization criteria of this policy, and is it described accurately? | That anyone has independently reproduced or verified the scientific claims |
| Peer review | Independent scientific experts, in a journal or equivalent process | Are the methods sound and the conclusions supported? | Outside SIP's curation. SIP does not perform it |

Rules:

- **Acceptance does not mean independent verification.** A curated dataset has passed the checks in this policy. SIP has not independently reproduced the estimates, audited the source samples or confirmed the submitter's claims.
- Public pages, catalog entries and records must say "curated by SIP" or "accepted under the SIP curation policy". They must not say "verified", "validated by SIP" or "peer reviewed" unless the record shows that specific activity and who did it.
- If a dataset was peer reviewed elsewhere, the record cites the publication (DOI). It does not claim the review as SIP's.
- Technical validation results are kept separate from the licensing check, as in [IMPLEMENTATION.md](IMPLEMENTATION.md) requirement T7. A dataset can pass one and fail the other.

## 3. Scope and eligibility

### 3.1 In scope

Population-level HLA and related immunogenetic data and metadata, such as:

- allele frequencies and haplotype frequencies by population, with their sample sizes,
- derived resources produced from such data (reduced loci, reduced resolution, converted nomenclature, aggregates),
- the discovery metadata that describes them.

The data are typically packaged as HFX archives (the `hfx` specification) and deposited in the SIP Zenodo community or listed in PHYCUS. Other population-level genetic marker data may be considered where a curator can apply sections 5 to 8. Requests outside this scope are referred to the Board.

### 3.2 Eligibility checklist

A submission is eligible for curator review only if all of these hold:

1. It is population-level (section 12).
2. It has an identified rights holder and a submitter with the authority to submit (section 11).
3. It has an explicit license that LICENSING.md section 5.1 does not classify as "not eligible" (section 9). A submission with no explicit license is not eligible until the license is resolved.
4. Its metadata meet section 4 at the required level.
5. Its provenance is stated (section 10).
6. It passes the technical validation in section 8.

### 3.3 Not eligible

- Individual-level or individually identifiable data (section 12).
- Data the submitter cannot show they have authority to share (section 11).
- Data with no license, or with a license the rights holder has not confirmed.
- Submissions that cannot be described accurately: unknown source, unstated method, or contradictory metadata that the submitter will not resolve.

## 4. Metadata completeness

Every accepted dataset has a metadata record. Fields are Required (R), Required where applicable (A) or Recommended (r). Field names follow the HFX specification where it defines them. Missing items are recorded as missing and never guessed.

| Field | Level | Notes |
|---|---|---|
| Title, description | R | Plain language. States the data type, loci, resolution and nomenclature release |
| Creators and rights holder | R | Names, affiliations, ORCID where available. The rights holder may be an institution |
| Contact | R | A persistent contact for correction requests |
| Population and cohort description | R | Section 5 |
| Sample size (number of individuals, chromosomes or alleles, stated which) | R | Per population |
| Loci covered and typing resolution | R | Section 6 |
| Estimation method and software with version | R | Section 7 |
| Data collection or typing period, and the date of the estimate | R | Dates can be a range |
| License (SPDX identifier or a custom license name and link) | R | LICENSING.md sections 3 and 5. For adapted resources, the source license (section 9) |
| Access conditions | A | Separate from license, LICENSING.md section 5.4 |
| Attribution text | R | As the rights holder requires (section 10) |
| Source and provenance | R | Section 10 |
| Ethics or institutional authorization statement | R | Section 11 |
| Related publications | r | DOI |
| Funding | r | |
| Known limitations | R | Section 7. "None known" is not a substitute for thinking about it |
| Persistent identifier and version | R | Section 13 |
| Permission to index and display discovery metadata | R | LICENSING.md section 6 |

A curator may accept a submission with a missing Recommended field. A missing Required field blocks acceptance, unless the Board or its designee grants an exception (section 15.5).

## 5. Population and cohort description

The description must let a reader judge whether the frequencies apply to their question. It states:

- how participants were recruited or selected (registry, donor program, clinical cohort, population survey, biobank) and any selection effect that could bias frequencies, such as donors selected for matching, patient cohorts, or exclusion criteria,
- the country or region and the time period,
- how population labels were assigned (self-report, administrative category, genetic inference), and by whom,
- the label vocabulary, and the reason when a legacy category is used. SIP records the label the source used. Curators do not relabel populations, and a derived dataset that merges or renames groups says so,
- the number of individuals per population and how related individuals, duplicates and withdrawals were handled,
- any relevant consent scope or restriction on population-level use.

Population labels describe the source's categories. They are not a statement by SIP about identity, ancestry or biology. Labels that could mislead or stigmatize are discussed with the submitter and recorded with the submitter's rationale. Curation does not require the label to be correct in any sociological sense. It requires it to be documented.

## 6. Nomenclature and typing resolution

- **Nomenclature release.** The record states the IPD-IMGT/HLA release (or equivalent database release) the allele names refer to. Names without a release are incomplete.
- **Resolution.** The record states the resolution of each locus (for example allele group, G group, P group, two-field, full-field) and the typing method where known. Mixed resolution within a locus is stated.
- **Ambiguity.** Ambiguous typings (for example G-group or multiple allele code ambiguity) are described, with how they were handled in estimation (section 7). Ambiguous data are not silently reduced to one allele.
- **Conversion.** A conversion between nomenclature releases or resolutions (for example reduction to two-field, retirement or renaming of alleles) is a transformation. It is recorded as one in the provenance (section 10), with tool and version. Frequencies that merge alleles are stated as merged.
- **Locus set.** The loci and the phase of haplotype data (which loci are in a haplotype) are stated.

## 7. Estimation method

Submitters state, and curators check for presence and consistency (not for correctness of the science):

- the estimation approach (for example direct counting for allele frequencies, expectation-maximization for haplotype frequencies with ambiguous phase),
- the software and version, and the key parameters (convergence criteria, handling of rare haplotypes, minimum frequency or trimming threshold),
- the input resolution and the handling of missing data,
- what was done to rare or unobserved alleles and haplotypes (kept, pooled, trimmed), and how the remaining frequencies were renormalized,
- uncertainty or confidence information, where the method provides it, and the sample size on which each estimate rests,
- known limitations, such as small samples, admixture, or loci with known typing artifacts.

Curators do not re-estimate. Where a method is unusual, a curator may ask the submitter for justification or refer the record to a scientific advisor. The record notes that the method is the submitter's and has not been reproduced by SIP (section 2).

## 8. Quality control and technical validation

Technical validation is run before curator review and again before publication.

Required checks (implemented by tools where available, otherwise by hand):

1. The file is valid against the HFX schema version it declares.
2. Frequencies are within range. Frequencies per locus (or per haplotype set) sum to 1 within a stated tolerance, or the sum is explained (for example after trimming).
3. Sample sizes are present and consistent with the frequencies (for example a frequency cannot be finer than the sample permits).
4. Allele names are syntactically valid for the stated nomenclature release, and unknown or retired names are flagged.
5. Population identifiers and labels in the file match the metadata record.
6. The license in the archive, the Zenodo record and the catalog entry are identical (LICENSING.md section 14, IMPLEMENTATION.md Z1 and T9).
7. There are no individual-level records and no direct identifiers (section 12).
8. Checksums of the deposited files are recorded.

Curators also review plausibility: a frequency pattern that is far outside what the population description and the literature suggest is queried with the submitter. A plausibility query is not an accusation, and a satisfactory answer is recorded.

Technical validation results are stored with the record, with the tool name and version and the date. A pass means the checks passed. It does not mean the data are correct (section 2).

## 9. Licensing

- The license rules are in [LICENSING.md](LICENSING.md). This policy adds curation procedure and does not alter them. Eligible licenses follow section 5.1 of LICENSING.md. The original data owner chooses the license, and curators and AI agents never choose or change it.
- A submission with no explicit license is not eligible for publication through the SIP curation workflow until the license is resolved.
- NonCommercial and NoDerivatives licenses are accepted on the terms of LICENSING.md section 5.1. Curators record the restriction, apply the wording rule of section 5.3 (not "unrestricted open data"), and record access conditions separately.
- **NMDP US datasets.** The existing US HLA frequency datasets are CC-BY-NC-ND-4.0. Adapted HFX archives built from them (for example trimmed or locus-reduced) carry the same license, CC-BY-NC-ND-4.0. Martin Maiers approved this on 2026-12-14, as recorded in LICENSING.md section 14. The HFX archive, the Zenodo record and the PHYCUS entry for each such dataset show the same identifier. Whether NoDerivatives permits adapted forms is a legal question that neither this policy nor the approval decides, and counsel review is still recommended. The untrimmed publication keeps its institutionally authorized license unless the rights holder approves a change.
- A derived resource keeps its source license unless the rights holder permits otherwise (LICENSING.md section 8). The curator confirms the source license is recorded and carried forward.
- When the license text and the submitter's description disagree, the license text and the rights holder decide. The curator holds the submission and asks.

Martin Maiers's 2026-12-14 approval is a direction by an individual. It does not substitute for Board approval of this policy.

## 10. Provenance and attribution

- **Provenance record.** For every dataset: source identifier (DOI or URL), source version, source license, who prepared the submission, and the date. For every transformation: operation, tool and version, parameters, input and output checksums, and date (as in LICENSING.md section 8.1). The chain is complete from the original source to the published file, or the gap is stated.
- **Attribution.** Attribution text follows the rights holder's requirements and the license. It survives re-publication: derived resources, HFX archives and catalog entries repeat it. Curators do not shorten or rephrase required attribution.
- **Credit.** Creators and contributors are named as the submitter states. Curators are acknowledged in the curation record, and are not listed as authors of the data.
- **Curation record.** Each decision records the reviewer's name, date, checks run, outcome and reasons.

## 11. Ethics and institutional authorization

- The submitter states that the data were collected and are shared under the applicable ethics review or exemption, consent terms and institutional or data-provider agreements. The statement names the authorizing institution or body where there is one.
- The submitter confirms the authority to submit and to license the data (aligned with IMPLEMENTATION.md requirement S5). Where a contract, data use agreement or institutional policy limits sharing, the submission records it as an access condition and obeys it.
- Curators check that the statement is present and not self-contradictory. They do not audit the underlying approval. SIP does not accept responsibility for the submitter's ethics review.
- Data from registries, donor programs or clinical programs need the authorization of the program or institution, not only of an individual researcher. A researcher's own statement is not sufficient where an institution holds the data.
- Evidence that consent or authorization was withdrawn or does not exist triggers section 14.
- This policy does not state requirements of any privacy law. Questions of that kind go to counsel. A separate data privacy and confidentiality policy is proposed in the [roadmap](ROADMAP.md).

## 12. Individual-level data exclusion

- SIP-curated resources contain population-level frequencies and aggregate counts only.
- Individual-level genotypes, donor or patient records, sample identifiers, and any data that identifies or could readily identify a person are excluded. This includes files that list rows per individual, even when names are removed.
- Small groups can identify individuals indirectly. Where a population cell is small enough that individuals could be inferred (for example a rare haplotype in a very small cohort), the curator asks the submitter how the risk was assessed, and may require pooling or suppression. SIP proposes no numeric threshold in this draft. Setting one is a decision for the Board and counsel (section 16).
- A submission found to contain individual-level data is withdrawn from the workflow immediately, any exposure is escalated to the Board (or its designee), and the submitter is informed. Contributors and agents must not commit such data to any SIP repository ([CONTRIBUTING.md](../CONTRIBUTING.md) section 5).
- Confidential or unpublished data must not be sent to AI services the data owner has not permitted (LICENSING.md section 9.1).

## 13. Persistent identifiers and versioning

- Each published dataset version has a persistent identifier, normally a Zenodo DOI. Versions of one dataset are linked through the concept DOI of the record.
- Versioning is semantic in intent: a **major** version changes the data or the method in a way that changes estimates, a **minor** version adds populations or loci, and a **patch** version corrects metadata or documentation without altering estimates. The record states the reason for each version.
- Published files are immutable. A change is a new version. The previous version stays accessible and states the version that supersedes it (section 14).
- The identifier of the nomenclature release, the HFX schema version and the tool versions are part of the version record.
- The archive, the Zenodo record and the PHYCUS entry point to each other by identifier. A catalog entry shows the latest version and links to the earlier versions.
- Deposits do not change the license of an existing record. A license change on a published record is a decision for the rights holder, as in IMPLEMENTATION.md requirement Z3.

## 14. Corrections, withdrawals and supersession

| Case | Procedure |
|---|---|
| Metadata error (typo, wrong link, missing field) | Correct through a patch version. Record what changed and why. |
| Data or method error found by submitter, curator or third party | The curator records the report, asks the submitter, and either publishes a corrected version that supersedes the earlier one or, if the error cannot be fixed, withdraws it. The earlier version carries a visible correction notice linking to the replacement. |
| Superseded | A newer version replaces the older one. The older record stays public with a notice and a link. Identifiers are not reused. |
| Withdrawn by the submitter or rights holder | The curator records the request and its reason. The dataset is marked withdrawn in PHYCUS, with a tombstone that keeps the identifier, title, date and reason category. Content removal depends on the cause and on what Zenodo and the license allow (see below). |
| Withdrawn by SIP | For a missing authorization, license conflict, individual-level data, or a serious unresolved error. The Board or its designee decides. The submitter is told the reason, unless law or safety limits that. |
| License or rights dispute | The record is placed on hold, and where public, marked as under review. The curator contacts the rights holder. SIP does not decide the dispute. |

Further rules:

- **Timelines (proposed).** Acknowledge a correction or withdrawal report within 10 business days, and state a plan or decision within 30 days. These are drafts for the Board to confirm.
- **What stays public.** Zenodo versions cannot generally be deleted once published, and the licenses of copies already distributed remain as they were when published. SIP does not undo downstream copies. Content removal from Zenodo is possible only in the situations Zenodo allows, and SIP asks Zenodo support in those cases, with the Board's approval. Counsel advises on cases involving personal data.
- **Notice, not erasure.** Where content remains public, it carries a notice that it is withdrawn or superseded and why.
- A change log is kept for each dataset with date, change, reason and the curator.
- A missing Required item (section 4) found after acceptance is handled as a metadata error where the data are unaffected. Otherwise it is handled as a data error.

## 15. Review and acceptance criteria

### 15.1 Workflow

1. **Submit.** The submitter provides the data, the metadata, and confirmations (rights, authorization, permission to index and display). In HFX Submit these are recorded in the audit trail (IMPLEMENTATION.md S5 to S8).
2. **Technical validation** (section 8).
3. **Curator review.** One curator completes the checklist below. A second curator reviews where the dataset is new to SIP, uses a custom license, carries NC or ND terms, or the first curator is the submitter. A curator never reviews their own submission alone.
4. **Decision.** Accepted, accepted with conditions, returned for revision, or rejected. The reasons are recorded.
5. **Publication.** The license is confirmed before any irreversible publication (IMPLEMENTATION.md S8). Only a human triggers publication.
6. **After publication.** Corrections and withdrawals follow section 14.

### 15.2 Acceptance checklist

A dataset is accepted when the record shows that:

- [ ] it is in scope and eligible (section 3),
- [ ] all Required metadata are present and consistent (section 4),
- [ ] the population and cohort description is complete (section 5),
- [ ] nomenclature, resolution and loci are stated (section 6),
- [ ] the estimation method is stated and the limitations are recorded (section 7),
- [ ] technical validation passed, or each failure is explained and accepted (section 8),
- [ ] the license is explicit, the same across archive, Zenodo and catalog, and eligible (section 9),
- [ ] provenance and attribution are complete (section 10),
- [ ] the authorization statement is present (section 11),
- [ ] the data are population-level only (section 12),
- [ ] an identifier and version are assigned (section 13),
- [ ] the record shows who curated it and when.

### 15.3 Roles

| Role | Responsibility |
|---|---|
| Submitter | Accuracy and completeness of the submission, rights, authorization and responses to queries |
| Curator | Applies this policy and records the decision. Appointed by the Board or its designee. No curators are appointed in this draft |
| Scientific advisor | Consulted on unusual methods or plausibility. Advises only |
| Board of Directors | Approves this policy, decides escalations and exceptions |
| AI agents | Run checks, draft records and summarize. They do not accept or reject datasets, choose licenses, publish or withdraw |

### 15.4 Conflicts of interest

A curator declares any role in the data's creation or any interest in the outcome, and does not decide on that submission alone.

### 15.5 Exceptions and review of this policy

- Exceptions follow LICENSING.md section 11. The Board or its designated representatives approve them in the issue that requested them. An exception cannot waive section 12.
- The Board, or its designee, reviews this policy at least every 12 months after approval, and when SIP adds a new resource type. Each review is recorded in the register. Any SIP member may request an out-of-cycle review by opening an issue.

## 16. Decisions needed from the Board and counsel

| # | Question |
|---|---|
| 1 | Approve this policy, or amend it, for use in R2. |
| 2 | Who owns this policy, and who appoints the curators and a scientific advisor? |
| 3 | Is a second-curator rule workable with the number of volunteers available? |
| 4 | A numeric small-cell or small-cohort threshold, or a case-by-case rule (section 12). Requires counsel. |
| 5 | The correction and withdrawal timelines (section 14). |
| 6 | Counsel review of the CC-BY-NC-ND-4.0 adapted HFX archives (section 9). |
| 7 | Whether curation is extended to data types beyond HLA population frequencies. |
| 8 | Whether a separate privacy and confidentiality policy ([ROADMAP.md](ROADMAP.md) item 6) must be approved first. |

## 17. Related documents

[LICENSING.md](LICENSING.md) · [IMPLEMENTATION.md](IMPLEMENTATION.md) · [ASSESSMENT.md](ASSESSMENT.md) · [README.md](README.md) (register) · [ROADMAP.md](ROADMAP.md) · [CONTRIBUTING.md](../CONTRIBUTING.md) · [DCO.md](../DCO.md)
