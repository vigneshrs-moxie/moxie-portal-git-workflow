# From your fork to production

How a change moves from your fork to production, in both lanes. The rules are in `AGENTS.md`; each step links the one it follows. The example ticket is ORBIT-123 (illustrative; use your real ticket).

| Lane | Use it for | PR #1 | PR #2 | The job ends |
| --- | --- | --- | --- | --- |
| Release | features, and bugs that are not critical or high on production | fork → same-named org branch | org branch → `staging` | when PR #2 merges |
| Hotfix | a critical or high bug on production ([Hotfix lane][hotfix]) | fork `hotfix/…` → same-named org `hotfix/…` | org `hotfix/…` → `main` | when the back-merge has brought the fix onto `staging` |

The weekly release (`staging` → `main`) is not part of any job. See "After PR #2: the weekly release" below.

## Release lane

### 1. Start the branch

Start from the org's `main` ([Starting a branch][start]). In your Orbit checkout:

```bash
git remote -v                                  # moxie = the org repo, origin = your fork
git fetch moxie --prune
git ls-remote --heads origin feature/orbit-123-ticket-comments   # both must print nothing
git ls-remote --heads moxie  feature/orbit-123-ticket-comments
git worktree add -b feature/orbit-123-ticket-comments ../orbit-ticket-comments moxie/main
git -C ../orbit-ticket-comments rev-parse HEAD  # the base SHA; note it
```

Then create the same-named org branch at that same SHA, so PR #1 has somewhere to land ([Branches][branches]):

```bash
gh api -X POST repos/Moxie-Pest-Control-Phoenix/moxie-portal/git/refs \
  -f ref=refs/heads/feature/orbit-123-ticket-comments -f sha=<base SHA>
```

GitHub refuses this if the branch exists already; then check where it points instead of changing it.

Need something that is only on `staging`? Start from `moxie/staging` instead and write down why ([Starting a branch][start]).

### 2. Build and check

Work in the worktree, in small commits. From `app/`, before opening a PR ([Checks before you open a PR][checks]):

```bash
npm run check     # typecheck, lint, tests
npm run build
```

Write down what ran and what passed; "not run" is a fine answer, a guess is not.

- A migration: create it with `npm run db:new -- <name> --before|--after` and test it on your local database only ([Migrations][migrations]).
- A feature staff outside the tech team will see: decide on a release switch before you plan ([When a feature needs a switch][when-switch], [How a switch works][how-switch]).
- A new access rule: declare its permission keys ([Permissions][permissions]).

### 3. PR #1: fork → same-named org branch

```bash
git fetch moxie && git merge moxie/main        # only if main moved; a merge, never a rebase
git push -u origin feature/orbit-123-ticket-comments
gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
  --head <your-github-user>:feature/orbit-123-ticket-comments \
  --base feature/orbit-123-ticket-comments \
  --title "Staff can comment on a ticket" --body-file pr1-body.md
```

The body is Orbit's own PR template, kept short for PR #1: [`pull-requests.md`](pull-requests.md). Read the whole diff on GitHub, then merge PR #1 yourself. Nothing reaches `staging` yet.

### 4. PR #2: org branch → staging

Once PR #1 shows **Merged**:

1. Run the "only my commits" check in [`branch-sync.md`](branch-sync.md). Only your task's commits (plus the PR #1 merge) may appear.
2. If GitHub shows conflicts with `staging`, follow [`staging-conflicts.md`](staging-conflicts.md) first.
3. Open it with the org branch as head:

   ```bash
   gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
     --head feature/orbit-123-ticket-comments --base staging \
     --title "Staff can comment on a ticket" --body-file pr2-body.md
   ```

4. When the required checks are green, you merge it. No approval is needed into staging ([Branches][branches]). After Thursday's 5 pm cut-off, staging takes only fixes for work already on it until the Monday release; holidays move the cut-off ([How a change reaches production][how]).

**The job is done when PR #2 merges.** Staging is the release candidate; what happens next is the weekly release.

### After PR #2: the weekly release

You don't open anything here. The steps, so you know what to expect (holidays and the Dec 22–Jan 3 freeze move these times; see [How a change reaches production][how]):

1. **Thursday 5 pm Phoenix (cut-off):** the release bot opens the release PR, `staging` → `main`, and keeps its description up to date as staging moves.
2. **Before Monday:** stakeholders test on staging. Work that failed team testing is reverted off staging by Monday 10 am; its branch stays open.
3. **Monday 12 pm Phoenix:** you approve the release PR (Raj when you are out) ([Branches][branches]; run `/release-check` first), and it is merged with a merge commit. The bot tags the version, writes the GitHub Release and back-merges `main` into `staging`.
4. **After the deploy:** run `/release-check after`. A release switch that was approved for this Monday is turned on in Admin → Switches ([Switches rely on the default][switch-default]).

Which steps are still done by hand at each automation stage is logged in [`ALIGNED.md`](../../../ALIGNED.md).

## Hotfix lane

Only for a critical or high bug on production ([Hotfix lane][hotfix]). Urgency removes waiting, not checks.

### 1. Branch from main

As in the release lane, step 1, with a `hotfix/` name:

```bash
git fetch moxie --prune
git worktree add -b hotfix/orbit-124-comment-save ../orbit-comment-save moxie/main
gh api -X POST repos/Moxie-Pest-Control-Phoenix/moxie-portal/git/refs \
  -f ref=refs/heads/hotfix/orbit-124-comment-save -f sha=<base SHA>
```

If it conflicts with `main`, merge `moxie/main` in. What it may never take in: [Taking staging into a branch][take-staging].

### 2. Regression test first

Write a test that fails without the fix, see it fail, then write the fix and see it pass ([Hotfix lane][hotfix]). Its file and test name go in the PR's "Regression test" field.

### 3. Test locally

From `app/`: `npm run check`, `npm run build`, the regression test, then try the fix yourself with `npm run dev` against your local copy of production.

**A hotfix with a migration** is tested here only, never on the preview (its migration must not reach the staging database early). Refresh your local copy from production first (`app/scripts/snapshot-local-db.sh`, run by you; it needs the production connection string), apply the migration locally with `npm run db:migrate -- <name>`, and try the fix on that data. Note the copy's date for the PR body.

### 4. PR #1: fork → org `hotfix/…`

Same as the release lane's PR #1. You merge it.

### 5. Test the org branch's Vercel preview

Vercel builds a preview for the org branch's head. Find its URL on the PR #1 merge commit's deployment on GitHub (or the `orbit-ship` preflight prints it as `Preview:`), and walk the acceptance steps.

- The preview uses the staging database, and sign-in goes through staging ([Environments][env]). Anything you do there changes staging data. If after signing in you end up on the staging or production site instead of the preview URL, or staging is down, write "Preview not testable: <what happened>" in the PR body instead of a pass.
- Emails from a preview go only to the test inbox (the email override is set for previews too), and FieldRoutes notes are dry-run ([Environments][env]). So you can check *what* would be sent, not that a real person got it. A code guard for a preview with the override missing is still planned.
- **A hotfix with a migration skips this step.** Write "Preview not testable: has a migration" in the PR body.

### 6. PR #2: org `hotfix/…` → main

```bash
gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
  --head hotfix/orbit-124-comment-save --base main \
  --title "Ticket comments save again" --body-file hotfix-body.md
```

The body is the hotfix template, its headings word for word, plus what you tested: [`pull-requests.md`](pull-requests.md#hotfix-pr-2-org-hotfix-branch--main). Check that GitHub's **Files changed** shows only the fix. The author reviews it and merges it with a merge commit; there is no recorded approval ([Hotfix lane][hotfix]).

**A before-deploy migration ships in two merges** (the migration first, then the code), because production applies migrations a short while after the new code is live. The steps are in the `orbit-ship` skill, "Hotfix lane", step 6; the rule is [Migrations][migrations] ("Expand, then contract").

### 7. After the merge: the back-merge

1. Run `/release-check after` and try the fix on production.
2. The back-merge bot opens `main → staging (sync)` and merges it once its CI passes ([How a change reaches production][how]).
3. **The job ends when the hotfix merge commit is on `staging`:**

   ```bash
   git fetch moxie
   git merge-base --is-ancestor <hotfix merge SHA> moxie/staging && echo "on staging"
   ```

4. If the bot's PR gets the `sync-conflict` label or its CI fails, it is assigned to you: follow [`staging-conflicts.md`](staging-conflicts.md#when-the-back-merge-gets-sync-conflict) within one working day.

[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
[branches]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#branches
[start]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#starting-a-branch
[take-staging]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#taking-staging-into-a-branch
[hotfix]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#hotfix-lane
[migrations]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#migrations
[when-switch]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#when-a-feature-needs-a-switch
[switch-default]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#switches-rely-on-the-default
[how-switch]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-switch-works
[permissions]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#permissions
[env]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#environments
[checks]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#checks-before-you-open-a-pr
