# Profile automation workflows

This directory contains GitHub Actions that refresh contribution statistics, activity feeds, and profile assets.

Do not add a `README.md` here. GitHub treats `.github/README.md` in a `username/username` profile repo as the profile landing page and will hide the root [`README.md`](../README.md).

---

## Workflows

- **`update_activity.yml`**: Runs on a 12-hour cron (`0 */12 * * *`), pushes to `master`, pull requests targeting `develop` or `master`, and `workflow_dispatch`. It executes inside a `python:3.12-slim` container. `actions/checkout` is SHA-pinned.

### Branching model: `develop` → `master`

The workflow has separate validation-only and update-and-promote paths:

1. **Validate** — every run byte-compiles `update_github_activity.py`, `download_badges.py`, and `design_tokens.py` with `python -m py_compile`. Pull-request runs check out the PR head and stop after validation; they do not generate or push updates.
2. **Generate + commit to `develop`** — on the schedule, manual dispatch, or a push to `master`, the job checks out `develop`, runs `update_github_activity.py`, and commits changed README/stat-card files to `develop` as `github-actions[bot]`. A push to `develop` by itself does not trigger this workflow.
3. **Promote to `master`** — the same run fast-forwards `master` to the resulting `develop` commit (`git merge --ff-only`) and pushes it. It never force-pushes; if the branches have diverged so a fast-forward is impossible, the job fails instead of overwriting history.

**`master` is the branch that actually renders as the public [github.com/knownassurajit](https://github.com/knownassurajit) profile page.** `develop` is where the bot's generated commits land first and pass validation before being promoted.
