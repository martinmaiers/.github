# Current repository licensing assessment

| Field | Value |
|---|---|
| Date | 2026-12-14 |
| Method | GitHub API (`license` field) and a shallow clone of each repository's default branch (`main`) |
| Status | Factual snapshot. It is not a policy and not a legal opinion |

This assessment changes nothing. License changes in other repositories are out of scope for [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2).

## 1. Summary

| Repository | License file | GitHub detected | Package metadata | README says | Result |
|---|---|---|---|---|---|
| [`hfx`](https://github.com/societyforimmunepolymorphism/hfx) | `LICENSE` (Apache 2.0 text) | `Apache-2.0` | `package.json`: `Apache-2.0` | no license section | Confirmed Apache-2.0 |
| [`hfx-tools`](https://github.com/societyforimmunepolymorphism/hfx-tools) | `LICENSE` (identical to `hfx`) | `Apache-2.0` | `pyproject.toml`: `Apache-2.0` | no license section | Confirmed Apache-2.0 |
| [`hfx-submit`](https://github.com/societyforimmunepolymorphism/hfx-submit) | `LICENSE` (Apache 2.0 text) | `Apache-2.0` | `pyproject.toml`: `Apache-2.0` | no license section | Confirmed Apache-2.0 |
| [`phycus`](https://github.com/societyforimmunepolymorphism/phycus) (SIP fork) | **none** | none | `pyproject.toml`: `LGPL-3.0-only` | `Apache-2.0. See LICENSE.` | **Inconsistent** |
| Canonical upstream `phycus` (outside the SIP organization) | **none** | none | `pyproject.toml`: `LGPL-3.0-only` | `Apache-2.0. See LICENSE.` | **Inconsistent** |

The earlier assessment held for HFX, HFX-tools and HFX-submit. For PHYCUS it was incomplete. There is no `LICENSE` file, as reported. The repository also contains two conflicting license statements.

## 2. PHYCUS finding

- No `LICENSE`, `COPYING` or `NOTICE` file exists in either the canonical repository or the SIP fork. GitHub detects no license.
- `pyproject.toml` declares `license = "LGPL-3.0-only"`.
- `README.md` states "Apache-2.0. See `LICENSE`." The referenced file does not exist.
- Without a license file, users have no clear grant of rights. A declaration in package metadata or README is not a substitute for the license text, and the two declarations disagree.
- The canonical upstream is owned outside SIP. SIP cannot decide this alone.

**Direction received (2026-12-14):** the creator of the canonical repository says PHYCUS is Apache-2.0 and the license file was omitted by mistake. This is a direction from the project lead, not a recorded decision of SIP or of the upstream organization, and no separate institutional review is recorded. The files in the repositories have not changed.

**Recommended next step:** The upstream owner records the Apache-2.0 decision. Then the canonical repository adds an Apache-2.0 `LICENSE` file and aligns `pyproject.toml` and README. Tracked in [`phycus#12`](https://github.com/societyforimmunepolymorphism/phycus/issues/12). Until the file exists, SIP materials should say that PHYCUS is intended to be Apache-2.0 and the license file is pending.

PHYCUS depends on `hfx-tools` (Apache-2.0). The dependency does not constrain PHYCUS to Apache-2.0, and this assessment does not draw conclusions about compatibility.

## 3. Other findings

| Finding | Detail | Suggested follow-up |
|---|---|---|
| Contribution guidance is thin | None of the four repositories has `CONTRIBUTING.md` or `CODE_OF_CONDUCT.md`. `hfx-tools` has a "Submitting changes" section in its README. `hfx-submit` has `.kiro/steering/` workflow files. No repository has `SECURITY.md`. | The shared files in this repository apply automatically to repositories without their own |
| `hfx-tools` README says "Create a feature branch (`feature/my-feature`)" | The SIP convention in `hfx-submit` steering is `<issue-number>-<short-slug>` | `CONTRIBUTING.md` here uses the SIP convention and allows a repository to document its own variation |
| No DCO or CLA anywhere | Contributions currently carry no recorded certification | [`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4) |
| HFX schema `license` object is minimal | See section 4 | [`hfx#12`](https://github.com/societyforimmunepolymorphism/hfx/issues/12) |
| PHYCUS code does not read license data | No reference to `license` in `phycus/` package code. Example HFX files in `submission/` carry no license | [`phycus#13`](https://github.com/societyforimmunepolymorphism/phycus/issues/13), [`phycus#4`](https://github.com/societyforimmunepolymorphism/phycus/issues/4) |
| HFX-tools handles license in Zenodo release config | `hfx-tools` requires a `license` string in the release configuration, prints it, and compares it with the Zenodo draft. It copies the HFX `license` object through reductions. It does not compare the Zenodo license with the HFX `metadata.license`, and does not warn about restrictive or incompatible licenses | [`hfx-tools#25`](https://github.com/societyforimmunepolymorphism/hfx-tools/issues/25) |

## 4. HFX schema: current license support

Source: `hfx.schema.json` (`$defs/license`, referenced by `metadata.license`) in `hfx` `main`. The `hfx-tools` bundled schemas 0.1.0 and 0.1.1 define the same object.

```json
"license": {
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "identifier": { "type": "string", "description": "SPDX identifier https://spdx.org/licenses/" },
    "licenseDescription": { "type": "string", "description": "Description of the license, if different from SPDX" }
  }
}
```

What works: a name, an SPDX identifier and a free-text description. `metadata.license` is optional.

Limitations against the proposed policy:

| # | Limitation | Why it matters |
|---|---|---|
| 1 | `metadata.license` is not required, and no property inside `license` is required | A file can omit the license, or give only `{}`. The "no explicit license" rule cannot be enforced by schema validation |
| 2 | No URL for the license text | No persistent link to full terms. Custom institutional licenses cannot point to their text |
| 3 | `identifier` is a free string, not validated against the SPDX list | Typos and non-SPDX values pass |
| 4 | One `license` field. It does not say whether it covers the frequency data, the metadata document, or both | The policy treats these as separate layers |
| 5 | No separate metadata license | Needed for CC0 discovery metadata alongside, for example, a CC BY-NC-ND dataset |
| 6 | No attribution or rights-holder field | Needed to preserve attribution text and credit |
| 7 | No access-rights or access-conditions field | Policy separates access conditions from license conditions |
| 8 | No provenance field for derived data. `hfx-tools` records the projection in `hfeMethod.parameters` because the schema forbids additional properties | License and source provenance of derived files cannot be stated in a standard place |
| 9 | Licenses of a dataset's separate files (`frequencyLocation` points to external data) cannot differ from the document's | Mixed-license collections need per-resource statements |

These are observations for the schema owners. They are not proposed schema text. Review is tracked in [`hfx#12`](https://github.com/societyforimmunepolymorphism/hfx/issues/12). This repository does not modify the HFX schema.

## 5. Zenodo records

Read from the Zenodo API on 2026-12-14. Nothing was modified.

| Record | Version | In SIP community | License |
|---|---|---|---|
| [10.5281/zenodo.25205224](https://doi.org/10.5281/zenodo.25205224), untrimmed nine-locus haplotype frequencies | 1.0.0 | yes | `cc-by-nc-nd-4.0` |
| [10.5281/zenodo.17966993](https://doi.org/10.5281/zenodo.17966993), US population frequency estimates | 1.0.0 | no | `cc-by-nc-nd-4.0` |

Both match the earlier description as CC BY-NC-ND 4.0. See [LICENSING.md section 14](LICENSING.md#14-existing-reference-datasets).

## 6. Existing Project 1 items

Searched all issues (open and closed) in the five repositories for licensing, governance, contribution, curation, DCO, code of conduct and policy. No existing issue covers governance, contribution policy or data curation policy. Related items:

| Item | Relationship | Action taken |
|---|---|---|
| [`hfx-submit#30`](https://github.com/societyforimmunepolymorphism/hfx-submit/issues/30) Human authorization step for license and publication | Covers the wizard license step | Reused. Target Release set to R3. Cross-referenced (it already has parent `hfx-submit#26`) |
| [`phycus#4`](https://github.com/societyforimmunepolymorphism/phycus/issues/4) catalog.json model with DOI and license | Data model for license in the catalog | Kept separate. Cross-referenced from `phycus#13` |
| [`hfx-tools#20`](https://github.com/societyforimmunepolymorphism/hfx-tools/issues/20) Contributor documentation and worked examples | Repository-level contributor docs | Left alone. Commented to link to the shared guide |
| `hfx-submit/docs/open-questions.md` Q5 | "Who owns the license decision, and which licenses are allowed? ... Needs SIP policy." | The licensing policy proposes the answer |
| [`hfx-submit#25`](https://github.com/societyforimmunepolymorphism/hfx-submit/issues/25) Secrets and token storage policy (closed) | Repository-level secrets policy | Input for the future security policy. Not a SIP-wide policy |

Open pull request on this repository: [`.github#1`](https://github.com/societyforimmunepolymorphism/.github/pull/1) from another agent. See the pull request description for the relationship to this work.
