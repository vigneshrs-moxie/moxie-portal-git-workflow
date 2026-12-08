# Conflicts with staging

Two situations, two procedures:

- **Your PR #2 says "This branch has conflicts"** (release lane): [below](#when-pr-2-conflicts-with-staging).
- **The back-merge bot's `main → staging (sync)` PR got the `sync-conflict` label, or its CI failed**, and it is assigned to you because you merged into `main`: [further down](#when-the-back-merge-gets-sync-conflict).

## When PR #2 conflicts with staging

Someone else's work reached `staging` after your branch was cut, and you both edited the same lines. You bring `staging` into your branch on your fork, resolve the conflicts, and send the result through a PR #1 again. PR #2 then updates itself.

This is a release-lane step only. The rule, and why a hotfix branch never does it: [Taking staging into a branch][take-staging]. Once a branch has taken staging in, it can't become a hotfix; the `orbit-ship` preflight then says "This branch has taken staging in". If a coding agent does this for you, it tells you in one line.

Worked example: collection rate, 2026-10-20. PR #2 = #129 conflicted with the damage list (#128). The fix went through sync PR #130, and the merge commit was `537035e1`.

```text
staging ──●───────●(#128 damage list)──────────────┐
           \                                       ↓ 2. merge staging in
fork branch ●──●──●(your work)─────────────────────●(merge commit) ── 6. push to fork
                   \ #108 (PR #1)                   \ 7. sync PR (fork -> org)
org branch ─────────●───────────────────────────────●── #129 (PR #2) is now mergeable
```

### Before you start

- PR #1 for the branch is **merged**, and PR #2 is open (draft is fine) and shows conflicts.
- You are in the task's worktree and it is clean: `git status --short` prints nothing.
- See which files conflict without touching anything:
  ```bash
  git fetch moxie
  git merge-tree --write-tree --name-only moxie/staging moxie/<branch>
  ```
  The lines after the first one are the conflicting files. `git log --oneline <merge-base>..moxie/staging -- <file>` shows which staging PR touched them.

### Steps

| # | Step | Command | Why |
| --- | --- | --- | --- |
| 1 | Get up to date | `git fetch moxie && git fetch origin`<br>`git merge --ff-only moxie/<branch>` | Merging PR #1 made a merge commit on the org branch. Fast-forwarding to it keeps fork and org history the same. `--ff-only` refuses rather than making a new commit |
| 2 | Merge staging in | `git merge --no-ff moxie/staging` | Git applies what it can and stops on the conflicts. Nothing is committed yet. **`git merge --abort` undoes everything** if it looks wrong |
| 3 | Fix each conflict | Edit the files listed as `UU` (both changed) or `AA` (both created) in `git status` | See "Resolving a conflict" below |
| 4 | Check what Git merged on its own | `npx prisma generate` (only if `schema.prisma` came in)<br>`npm run check` and the focused tests for the area, from `app/` | Files without markers can still be broken (a big outside PR may have deleted a file you use). See "Things that bite" |
| 5 | Commit | `git add <fixed files>`<br>`git commit` | In the message, list each conflict and how you fixed it |
| — | Scope check | `git diff --stat moxie/staging HEAD` | Must list **only your task's files**. If anything else shows up, stop and find out why |
| 6 | Full check, then push | `cd app && npm run check`<br>`git fetch moxie` (anything new on staging? repeat from 2)<br>`git push origin <branch>` | A normal push. **Never force-push** |
| 7 | Sync PR (PR #1 again) | Fork `<branch>` → org `<branch>` | Body: [`pull-requests.md`](pull-requests.md#sync-pr-after-merging-staging-into-your-branch). You review and merge it yourself, as with any PR #1 |
| 8 | Back to PR #2 | Check that PR #2 says it can merge and its **Files changed** count matches your task. Remove any conflict note from its description and mark it ready | It merges once the required checks are green |

### Resolving a conflict

Git marks each conflict like this:

```text
<<<<<<< HEAD
your branch's lines
=======
staging's lines
>>>>>>> moxie/staging
```

Edit the block until it reads the way the **combined** code should, then delete all three marker lines. Usually you keep both sides' work:

- **Both added imports in the same spot:** keep both lists.
- **Both created the same new file (`AA`):** there's no shared original. Look at each side's whole version (`git show :2:./path` = yours, `git show :3:./path` = staging's) and write one file that keeps every test or function from both.
- **Both changed the same logic:** understand what each side meant first. If it isn't obvious, ask the author of the staging change; `git log moxie/staging -- <file>` shows who.

Before committing, check that no markers are left: `grep -nE '^(<<<<<<<|=======|>>>>>>>)' <file>`.

### Things that bite

- **Tests that count things.** If your feature adds a tile, column or button, staging's tests may count the old number. Update the count and add a comment saying why. (#130: help-cursor tiles went 7→8 and 8→9 for the new Collection tile.)
- **Shared sample data.** Staging's tests may build objects without your new fields, so typecheck fails. Add the field.
- **Cache key versions.** If both sides bumped a cache key version (for example `field-dashboard:v3` → `v4`), they now mean two different payloads under one name. Bump past both.
- **Typecheck errors in code you never touched, right after the merge.** Staging probably changed `schema.prisma`. Run `npx prisma generate` (it only rebuilds generated code, no database) and typecheck again.
- **Files deleted on staging.** A large outside PR can delete files it thinks are unused (v1.14.0: `ui/avatar.tsx`, still used by the Switches screen). The typecheck after the merge catches it.
- **Staging migrations and your local database.** A migration that came in from staging isn't applied to your local database, so pages that use it may error on localhost. Apply it locally with `npm run db:migrate -- <name>` if you need those pages ([Migrations][migrations]).
- **The pre-commit hook runs `eslint --fix` on every staged file, including staging's.** The scope check after committing proves it didn't change them.
- **zsh and `git show`:** write `"${tree}:path"`, not `$tree:path`. zsh reads `:a`, `:h` and similar as path modifiers.

### GitHub's web editor

The **Resolve conflicts** button on PR #2 works for a two-line import clash. But it commits straight to the org branch, skips your local checks, and can't handle files both sides created. Prefer the steps above.

## When the back-merge gets `sync-conflict`

After every push to `main` (the Monday release or a hotfix), the back-merge bot opens `main → staging (sync)` and merges it itself once CI passes. When it can't, it labels the PR `sync-conflict` (or leaves it with failed CI), assigns whoever merged into `main`, and comments with what to do ([How a change reaches production][how]). Fix it within one working day: the next release waits until `staging` contains `main`.

`main` is protected, so the fix can't go on the bot's PR. It goes on a separate branch. The bot's comment gives the exact branch name: `sync/main-into-staging-<date>-<n>` (the Phoenix date and the sync PR's number). Its commands say `origin` because they assume a clone where `origin` is the org; in the team's clones the org is `moxie`:

```bash
git fetch moxie
git switch -c sync/main-into-staging-<date>-<n> moxie/main
git merge moxie/staging                    # fix the conflicts as in "Resolving a conflict" above
cd app && npx prisma generate && npm run check && cd ..   # prisma generate only if schema.prisma came in
git add <fixed files> && git commit        # name each conflict and how you fixed it
git push -u moxie sync/main-into-staging-<date>-<n>
```

Do this in a fresh worktree, not in a task worktree. The push goes to the org: you run it yourself (agents hand you the line; they never push to the org).

1. Open `sync/main-into-staging-<date>-<n>` into `staging` and merge it with a **merge commit**, not squash or rebase.
2. Close the bot's sync PR. If `main` moved meanwhile, the bot opens a fresh one on the next push.
3. For a hotfix job, check the hotfix merge commit is now on `staging` ([`branch-sync.md`](branch-sync.md#checking-the-back-merge-after-a-hotfix)); the job ends there.

**CI failed on the bot's PR** (no conflict): open the failed run and find out why. A flaky run: re-run it. A failure that needs a code change: the same `sync/main-into-staging-…` route as above, since `main` is protected.

If the bot itself failed and no sync PR exists, a release approver opens the back-merge by hand ([How a change reaches production][how]).

[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
[take-staging]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#taking-staging-into-a-branch
[migrations]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#migrations
