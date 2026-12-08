# Opening the pull requests

How to open each pull request with Orbit's own templates. The rules for titles, tickets, migrations, switches and production steps are in [Pull requests][prs]; the hotfix ones in [Hotfix lane][hotfix].

Orbit has three templates, in the Orbit repository:

| Template | Used by | Read it with |
| --- | --- | --- |
| `.github/pull_request_template.md` | PR #1, PR #2 into `staging`, sync and follow-up PRs | `git show moxie/main:.github/pull_request_template.md` |
| `.github/PULL_REQUEST_TEMPLATE/hotfix.md` | a hotfix PR #2 into `main` | `git show moxie/main:.github/PULL_REQUEST_TEMPLATE/hotfix.md` |
| `.github/PULL_REQUEST_TEMPLATE/release.md` | the weekly release PR, only when the bot fails and it is opened by hand | `git show moxie/main:.github/PULL_REQUEST_TEMPLATE/release.md` |

Always read the template from `moxie/main` before writing a body, so a changed template is picked up. Keep its headings word for word and in order. The `orbit-ship` skill fills them for you (its `pr-body.md` has the exact skeletons).

## Before any PR

1. Check head and base, repository **and** branch: a fork branch and an org branch share a name but are two different branches.
2. Read the whole diff, not only the last commit. Look for secrets, generated files and changes outside the task.
3. Run the checks ([Checks before you open a PR][checks]) and write down what ran.

## The title

The title becomes the change's line in the release notes ([Pull requests][prs]). Write what changed the way a staff member would say it:

- Good: "Office admins can edit a person's email", "Ticket comments save again".
- Not: `feat(feedback): ORBIT-123 add ticket comments` (no prefix, no ticket number; the ticket goes on the `Ticket:` line).

Use the same title for PR #1 and PR #2.

## PR #1: fork → same-named org branch

Short: a few lines per section.

```bash
gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
  --head <your-github-user>:<branch> --base <branch> \
  --title "<plain words>" --body-file pr1-body.md
```

Fill the template:

- `Ticket:` ORBIT-### or the Portal Feedback link, or `none`.
- **What changed and why:** one or two sentences, then 3–5 one-line bullets.
- **How it was tested:** one line ("`npm run check` and build pass; tried locally"). Say "not run" for anything that didn't run.
- **Migrations:** `none`, or one line per migration: its name and its `-- run:` phase.
- **Release switch:** `none`, or the switch's key in `feature-catalog.ts`.
- **Production steps:** `None.`, or what release day needs beyond the merge.

Then read it on GitHub and merge it yourself. After it is open, paste its URL into the ticket's **Pull requests** field (and the branch into **Branches**). Never write `Closes #123` for ORBIT-123: it would close GitHub issue #123.

## PR #2: org branch → staging

Only after PR #1 shows **Merged**, and after the "only my commits" check in [`branch-sync.md`](branch-sync.md).

```bash
gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
  --head <branch> --base staging \
  --title "<same title as PR #1>" --body-file pr2-body.md
```

`--head` is the bare branch name: with `--repo` set to the org, `gh` uses the org's branch. Add `--draft` while conflicts remain ([`staging-conflicts.md`](staging-conflicts.md)).

Same template, with the detail a reader needs:

- **What changed and why:** as PR #1, plus a link to PR #1.
- **How it was tested:** the checks and their results, the numbered steps to try it on staging, and the files-changed count so anyone can compare it with GitHub's.
- **Migrations / Release switch:** as PR #1.
- **Production steps:** every Vercel setting to set or leave unset, existing settings the change now depends on, any step done by hand on release day, and what to check after the deploy. `None.` if there is nothing. `/release-check` copies this section into the release, so it is the only place the release learns them.

No approval is needed into staging ([Branches][branches]); Vignesh merges it once the required checks are green. After Thursday's 5 pm cut-off, staging takes only fixes for work already on it until the Monday release; holidays move the cut-off ([How a change reaches production][how]). Ask for a reviewer only when you want one: `gh pr edit <n> --repo Moxie-Pest-Control-Phoenix/moxie-portal --add-reviewer <handle>`.

## Hotfix PR #2: org hotfix branch → main

```bash
gh pr create --repo Moxie-Pest-Control-Phoenix/moxie-portal \
  --head hotfix/<name> --base main \
  --title "<what was fixed, in plain words>" --body-file hotfix-body.md
```

Use the hotfix template's headings, word for word (CI's Hotfix fields check reads them): **Severity** (`critical` or `high`), **What is broken and since when**, **Portal Feedback link**, **The fix**, **Migration** (`no`, or `yes, before-deploy <name>` / `yes, after-deploy <name>`), **Regression test** (file and test name), **Rollback**. Then add what you tested: the local checks, the local try, and the preview result, or "Preview not testable: has a migration" ([`fork-to-release.md`](fork-to-release.md#5-test-the-org-branchs-vercel-preview)).

Labels (`hotfix`, `sev:…`) come from CI; don't add them by hand. The author reviews and merges it with a merge commit ([Hotfix lane][hotfix]).

## Sync PR: after merging staging into your branch

When you cleared a conflict by merging `staging` into a release-lane branch ([`staging-conflicts.md`](staging-conflicts.md)), the fix goes back through a PR #1 (fork → same-named org branch). Its diff shows every staging change the branch hadn't seen; say so at the top:

- **What changed and why:** "Merge conflict fix for PR #2 #NNN, no new feature work", why the diff is large, and each conflict with how you fixed it (`git show <merge commit>` shows just those).
- **How it was tested:** the checks after the merge, and the scope check (`git diff --stat moxie/staging HEAD` lists only the task's files).
- The other sections as in PR #1.

## Follow-up PR #1: changes asked for on PR #2

A change asked for on PR #2 travels through the fork: commit on the fork branch, push, open a PR #1 again (fork → same-named org branch) titled "Follow-up for <reviewer>'s review on PR #2", merge it, and PR #2 picks up the commits. Ask the reviewer to look again if there was one. The `orbit-ship` skill's "Review rounds" has the reply style.

## The weekly release PR

Opened by the release bot at the Thursday cut-off ([How a change reaches production][how]); you don't write it. If the bot fails, Vignesh opens it by hand with the release template. Check it with `/release-check`.

[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
[branches]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#branches
[prs]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#pull-requests
[hotfix]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#hotfix-lane
[checks]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#checks-before-you-open-a-pr
