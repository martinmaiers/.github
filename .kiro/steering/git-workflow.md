---
inclusion: always
---

# Git fork workflow

Same method as the other SIP repositories (see `hfx-submit/.kiro/steering/git-workflow.md`).

- `origin` is the personal fork `martinmaiers/.github`. `upstream` is `societyforimmunepolymorphism/.github`.
- Never push to `upstream`. Push feature branches to `origin` only.
- Sync: `git checkout main && git pull upstream main && git push origin main`.
- Branch: `<issue-number>-<short-slug>`. Merge `upstream/main` into it before opening the PR.
- Open the PR from the fork to `upstream`. Link the issue (`Closes societyforimmunepolymorphism/.github#N`) and add the PR to Project 1.
- Do not merge pull requests. A human approves and merges.
- Never rewrite shared history or force-push `main`.
- Before starting, check open PRs and issues in this repository. Other agents may be working here. Coordinate through the issue and the project board.
