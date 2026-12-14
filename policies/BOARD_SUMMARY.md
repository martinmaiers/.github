# Summary for the SIP Board of Directors

**Proposed SIP Open Science and Licensing Policy, version 1.0-draft.** Decision requested: approve, amend or reject. Full text: [LICENSING.md](LICENSING.md). Nothing here is in force until the Board decides.

## Principle

SIP-developed infrastructure should be openly licensed. SIP-curated scientific data should be as open as possible, while original data owners retain control over licensing.

## What the policy proposes

- **Software and schemas:** Apache-2.0 by default. Exceptions need Board or designee approval.
- **Documentation:** CC-BY-4.0. **SIP discovery metadata and synthetic test data:** CC0-1.0.
- **Frequency datasets:** CC-BY-4.0 preferred, CC0-1.0 encouraged. Data owners choose the license. SIP does not change it.
- **Accepted dataset licenses:** CC0, CC BY, CC BY-SA, CC BY-NC (with documented restrictions), and, discouraged, CC BY-ND and CC BY-NC-ND. Custom licenses get curator review. A dataset with no license cannot be published through SIP curation until resolved.
- **Wording:** datasets with NC or ND terms are not described as unrestricted open data.
- **Ownership:** contributing does not transfer copyright to SIP.
- **Contributions:** lightweight DCO sign-off. No copyright assignment, no CLA unless a need is shown.
- **AI-assisted work:** a human stays responsible. Confidential and unpublished data stay away from unauthorized AI services. AI agents never choose or change a third party's data license.
- **Review:** at least every 12 months.

## Findings

| Finding | Detail |
|---|---|
| HFX, HFX-tools, HFX-submit | Apache-2.0 confirmed (LICENSE file, GitHub, package metadata) |
| PHYCUS | **No LICENSE file.** `pyproject.toml` says LGPL-3.0-only. README says Apache-2.0. Apache-2.0 is the confirmed intent (the canonical repository creator says the file was left out by mistake). The file and metadata still need fixing in the canonical repository, which is outside SIP ([`phycus#12`](https://github.com/societyforimmunepolymorphism/phycus/issues/12)) |
| Existing reference datasets on Zenodo | Both records show CC BY-NC-ND 4.0. They stay as they are. Adapted HFX archives carry the same license (approved 2026-12-14). The policy only suggests a future conversation with the rights holder |
| HFX schema | Has a small optional `license` object. It has no license link, no metadata-license field, no attribution field and no access-conditions field ([`hfx#12`](https://github.com/societyforimmunepolymorphism/hfx/issues/12)) |
| Existing governance material | None. No contributing guide, code of conduct or security policy in the four repositories |

## What this does not do

It relicenses nothing, changes no other repository, and does not adopt a code of conduct, security policy or curation policy.

## Decisions requested

1. Approve, amend or reject the licensing policy.
2. Ratify the policy owner (SIP web committee chair) and how approval is recorded.
3. Confirm DCO as the contributor certification.
4. Decide whether SIP counsel should review the policy and the PHYCUS licensing question.
5. Indicate which roadmap policies to pursue first ([ROADMAP.md](ROADMAP.md)).

## Work tracking

Parent issue: [`.github#2`](https://github.com/societyforimmunepolymorphism/.github/issues/2), goal G7, priority P1, target release R2. Sub-issues: Board approval (`.github#3`), PHYCUS licensing (`phycus#12`), HFX schema review (`hfx#12`), HFX-tools (`hfx-tools#25`), contributor certification (`.github#4`), HFX Submit license step (`hfx-submit#30`, reused), PHYCUS display and filtering (`phycus#13`), data curation policy (`.github#5`), software governance policy (`.github#6`).
