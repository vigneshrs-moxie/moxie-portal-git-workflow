# Keeping branches in step

`staging` should always contain everything in `main`. When it does, a branch cut from `main` shows only its own commits in a PR to `staging`. When it doesn't, PR #2 drags in other people's work (this is what happened to #80, which carried 29 unrelated files).

```text
main ─────●──────────────●(release)──────●(hotfix)──
           \              \ back-merge     \ back-merge
staging ────●───●───●──────●───────●────────●────────
                 ↑ PR #2
your branch (from main) ──●──●┘
```

## Who moves what

| Flow | How | Rule |
| --- | --- | --- |
| your branch → `staging` | PR #1 then PR #2 ([`fork-to-release.md`](fork-to-release.md)) | [Branches][branches] |
| `staging` → `main` | the release bot's weekly release PR | [How a change reaches production][how] |
| `main` → `staging` | the back-merge bot, after every push to `main` (a release or a hotfix); it merges its own PR once CI passes | [How a change reaches production][how] |
| `staging` → your branch | only to clear a conflict before PR #2, release lane only | [Taking staging into a branch][take-staging] |
| `main` → your branch | before pushing, if `main` moved: `git merge moxie/main` | |

## Day to day

1. **Start of day:** `git fetch moxie --prune`.
2. **New task:** a worktree and branch from `moxie/main` ([`fork-to-release.md`](fork-to-release.md), step 1).
3. **Before each push:** `git fetch moxie`; if `main` moved, `git merge moxie/main` (a merge, never a rebase once the branch is on your fork).
4. **After PR #2 merges:** the job is done. Your work ships at the next Monday release. After Thursday's 5 pm cut-off, staging takes only fixes for work already on it until the Monday release; holidays move the cut-off ([How a change reaches production][how]).

## The "only my commits" check, before PR #2

```bash
git fetch moxie
git log --oneline moxie/staging..moxie/<branch>
```

Every line must be your task's commit or the PR #1 merge.

- **Other people's commits show up:** `main` is ahead of `staging`, usually because the back-merge bot's PR (`main → staging (sync)`) is still open or stuck. Look at it on GitHub: if it is waiting for CI, wait; if it has `sync-conflict` or failed CI, it is assigned to whoever merged into `main` ([`staging-conflicts.md`](staging-conflicts.md#when-the-back-merge-gets-sync-conflict)). Check again once it has merged.
- **Files changed** on GitHub should match what you expect for the task.
- **GitHub shows conflicts with `staging`:** [`staging-conflicts.md`](staging-conflicts.md).

## Checking the back-merge after a hotfix

A hotfix job ends when its merge commit is on `staging`:

```bash
git fetch moxie
git merge-base --is-ancestor <hotfix merge SHA> moxie/staging && echo "on staging"
```

Nothing printed means the back-merge hasn't landed yet. Look at the bot's open `main → staging (sync)` PR to see why.

[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
[branches]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#branches
[take-staging]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#taking-staging-into-a-branch
