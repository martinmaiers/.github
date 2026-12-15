# Contributing to SIP projects

This is the default contribution guide for repositories in the Society for Immune Polymorphism (SIP) GitHub organization. GitHub shows it in any repository that has no `CONTRIBUTING.md` of its own.

> **Status: proposed.** The licensing and certification parts of this guide follow the [proposed Open Science and Licensing Policy](policies/LICENSING.md) (1.0-draft), which the SIP Board has not approved. Until it is approved, treat those parts as recommendations. The repository's own `LICENSE` file is the license of the code you contribute.

A repository may have its own `CONTRIBUTING.md` for project details such as setup, test commands and style. That file should link here and should not contradict this guide. Where a repository's instructions differ on a tooling detail, follow the repository and mention the difference in your pull request.

## 1. Start from an issue

- All substantial work has a GitHub issue in the repository that owns the code.
- Search existing issues and the [project board](https://github.com/orgs/societyforimmunepolymorphism/projects/1) before opening a new one.
- Comment on the issue to say you are working on it.

## 2. The SIP GitHub Project

The [HFX Ecosystem project](https://github.com/orgs/societyforimmunepolymorphism/projects/1) is the planning record for the HFX ecosystem. Issues carry a Goal (G1 to G7), Component, Target Release (R1 to R5), Priority and Status. Maintainers set these. Add new issues to the project, or ask a maintainer to. Do not create separate projects for the same work.

## 3. Forks and pull requests

1. Fork the repository to your own account. Your fork is `origin`. The SIP repository is `upstream`.
2. Keep `main` in sync with `upstream/main`.
3. Create a branch named `<issue-number>-<short-slug>` (for example `42-add-license-check`).
4. Merge `upstream/main` into your branch before opening the pull request.
5. Push to your fork and open a pull request against the SIP repository.
6. In the description, link the issue (`Closes societyforimmunepolymorphism/<repo>#<number>`).
7. Do not push to `upstream`, rewrite shared history, or force-push `main`.
8. Do not merge your own pull request. A maintainer merges after review.

## 4. Testing and code review

- Add or update tests for behavior you change. Run the repository's test and lint commands before requesting review (see its README).
- Keep pull requests focused. Unrelated refactors belong in separate pull requests.
- Update documentation when behavior changes.
- At least one maintainer other than the author reviews each pull request. Address review comments in new commits and avoid rewriting history during review.

## 5. Scientific reproducibility

- Record where data came from: source identifier (DOI or URL), version, license and date.
- Record how results were produced: tool name and version, parameters and, for transformations, what was changed.
- Do not commit data you cannot share. Never commit individual-level genetic data or unpublished scientific data.
- Prefer small synthetic examples for tests. Say that they are synthetic.
- Do not silently alter scientific values. Frequency changes (such as marginalization or reduction) must be explicit and documented.
- Where practical, make results re-runnable from a documented command.

## 6. Licensing and contribution responsibilities

Proposed in the [licensing policy](policies/LICENSING.md):

- You keep the copyright in your contribution. SIP does not ask for copyright assignment.
- You confirm you have the right to submit your contribution under the repository's license. SIP proposes the [Developer Certificate of Origin](DCO.md) (DCO 1.1). Sign off every commit with `git commit -s`, which adds `Signed-off-by: Your Name <email>`. See [section 6.1](#61-signing-off-commits).
- Keep the license and notices of any third-party code or data you include. Do not add material whose license you cannot confirm.
- For datasets, identify the license, any access restrictions, attribution and provenance. The data owner chooses the license. SIP will not change it for you.
- Do not describe a dataset with NonCommercial or NoDerivatives terms as unrestricted open data.

### 6.1 Signing off commits

Proposed procedure, tracked in [`.github#4`](https://github.com/societyforimmunepolymorphism/.github/issues/4). The full text and rules are in [DCO.md](DCO.md).

- Add the sign-off when you commit: `git commit -s -m "message"`.
- Forgot? For the latest commit run `git commit --amend -s --no-edit`. For every commit on your branch run `git rebase --signoff <base-branch>`, then `git push --force-with-lease` to your own fork. Never rewrite shared history.
- Use your real name and an email address you control.
- **AI-assisted commits:** the accountable human signs off, after reading the change. An AI tool is not a certifying party and must not be named as the signer. Mention the tool in the pull request.
- SIP repositories can opt in to an automated check with the reusable workflow `.github/workflows/dco.yml`. It is not enabled in any repository yet. Where it is enabled, a pull request with an unsigned commit fails the check.

## 7. Responsible use of AI coding agents

AI tools are welcome. This is a proposed practice. A fuller policy is on the [roadmap](policies/ROADMAP.md).

- A named human is responsible for every pull request, including AI-assisted ones. That human signs off the commits (see [6.1](#61-signing-off-commits)).
- Say in the pull request that AI tools helped, and which.
- Read the diff and run the tests yourself before asking for review. Generated code gets the same review as other code.
- Do not submit generated code you know or suspect copies material under an incompatible license.
- Do not give an AI service confidential information, credentials, or unpublished scientific data unless your institution and the data owner permit it.
- Never place secrets in code, issues, logs or prompts.
- Agents work from an issue, on a branch, in a fork. Agents do not merge pull requests, publish datasets, change infrastructure, or choose or change the license of third-party data.
- When several agents work in the same repository, coordinate through issues and the project board and use a separate branch (or Git worktree) for each task.

## 8. Security and conduct

- Report suspected vulnerabilities privately to the maintainers. Do not open a public issue with exploit details. A SIP security policy is only proposed (see the [roadmap](policies/ROADMAP.md)).
- Be respectful and constructive. A code of conduct has not yet been adopted ([placeholder](CODE_OF_CONDUCT.md)).
