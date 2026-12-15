# Developer Certificate of Origin and sign-off procedure

| Field | Value |
|---|---|
| Version | 1.0-draft |
| Status | **Proposed for SIP Board approval. Not approved. Not in force.** |
| Scope | Software contributions to SIP repositories (code, schemas, documentation, tests) |
| Approval authority | SIP Board of Directors |
| Approval date | none |
| Decision recorded | Martin Maiers decided on 2026-12-14 to use a DCO and not a CLA ([`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4)). This is a direction from the project lead. It is not a Board approval. |
| Tracking | [`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4) |

This procedure implements section 9 of the proposed [Open Science and Licensing Policy](policies/LICENSING.md). Until the Board approves it, treat it as a recommendation. This document is not legal advice. Questions about what the certification means in law go to SIP counsel.

## 1. What a sign-off is

A contributor adds a `Signed-off-by:` line to each commit. The line states that the contributor makes the certification below for that commit. SIP does not ask for copyright assignment and does not use a Contributor License Agreement. The contributor keeps the copyright. The license of a contribution is the license of the repository it goes into.

The sign-off is a statement by a person. It is not a cryptographic signature and is separate from GPG or SSH commit signing.

## 2. Certification text

The text below is the Developer Certificate of Origin, version 1.1, copied verbatim from <https://developercertificate.org/> (read 2026-12-15). Its license permits verbatim copies and forbids changes. Do not edit it.

```text
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.


Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

## 3. How to sign off

Use your real name and an email address you control. Git takes both from `user.name` and `user.email`.

```bash
git commit -s -m "Add locus filter"      # adds the Signed-off-by line
git commit --amend -s --no-edit          # add it to the latest commit
git rebase --signoff <base-branch>       # add it to every commit on your branch
```

The result is a trailer at the end of the commit message:

```text
Signed-off-by: Jane Researcher <jane@example.org>
```

After rewriting commits on your own pull request branch, push with `git push --force-with-lease` to your fork. Never rewrite shared history or force-push `main`.

## 4. AI-assisted commits

This repeats and refines the [AI provisions](policies/LICENSING.md) of the proposed licensing policy.

- The accountable human signs off. That is the person who reviewed the change and takes responsibility for it, normally the person who asked for it and opens the pull request.
- An AI tool or agent does not sign off and is not a certifying party. A `Signed-off-by:` line must never name an AI tool as the certifier. A line the agent adds on behalf of the human it works for is acceptable only when that human has read the change and agrees to the certification.
- The human certifies items (a) to (d) for the whole change, including the generated parts. Do not sign off on output you know or suspect reproduces material under an incompatible license.
- Disclose the tool in the pull request description, as [CONTRIBUTING.md](CONTRIBUTING.md#7-responsible-use-of-ai-coding-agents) asks. Optionally add an `Assisted-by: <tool>` trailer. Such a trailer is informational and never replaces the sign-off.
- Do not give an AI service confidential information, credentials or unpublished scientific data unless your institution and the data owner permit it.

## 5. Enforcement

The reusable workflow [`.github/workflows/dco.yml`](.github/workflows/dco.yml) fails a pull request check when any non-merge commit lacks a well-formed `Signed-off-by: Name <email>` trailer.

- **It is not enabled anywhere.** It runs only in a repository that adds a caller workflow. This repository does not enable it for other SIP repositories. The owners of each repository decide whether and when to opt in.
- Caller example:

  ```yaml
  name: DCO
  on:
    pull_request:
  permissions:
    contents: read
  jobs:
    dco:
      uses: societyforimmunepolymorphism/.github/.github/workflows/dco.yml@main
  ```

  Pin to a tag or commit SHA after approval. An optional `exempt-emails` input skips commits from named bot addresses.
- Merge commits are skipped.
- Limits of the check (shortcut: format check only, upgrade if abuse appears): it confirms the trailer exists and is well formed. It does not confirm that the name matches the commit author, that the person is who they claim to be, or that the certification is true. Reviewers remain responsible for those judgments.
- Required status: whether the check blocks merging is a branch-protection setting of each repository. It is not set here.

## 6. Existing commits

Commits made before adoption carry no recorded certification (see [ASSESSMENT.md](policies/ASSESSMENT.md)). This procedure does not retroactively sign anything. It applies to commits in pull requests opened after a repository opts in.

## 7. Open questions for the Board

| # | Question |
|---|---|
| 1 | Approve DCO 1.1 as the contributor certification for SIP software (the project lead has directed this). |
| 2 | Which legal entity should the project license and copyright statements refer to? Tracked with [`.github#3`](https://github.com/societyforimmunepolymorphism/.github/issues/3). |
| 3 | Should the check also require the sign-off name or email to match the commit author or committer? Stricter, but it rejects legitimate cases such as a maintainer signing off a fix on behalf of a contributor. |
| 4 | Which repositories opt in, and should the check be a required status? |
| 5 | Are DCO sign-offs also wanted on contributions to curated data and metadata, or only on software? The data side is covered by [DATA_CURATION.md](policies/DATA_CURATION.md). |
