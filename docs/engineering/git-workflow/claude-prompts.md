# Prompts for a coding agent

Prompts to paste into Claude Code for Orbit work outside a `/feature` or `/bugfix` job (inside a job, Starbase and the skills do this for you). Each one sends the agent to `AGENTS.md` for the rules and to these how-tos for the steps. Agents never merge, approve or push to `staging` or `main` ([Agents never][never]).

Replace the bracketed parts.

## A. Plan a feature (read-only)

```text
Read Orbit's AGENTS.md (git show moxie/main:AGENTS.md), then fork-to-release.md and feature-process.md from the in-house how-tos. Plan this feature: [ORBIT-### and link, what it should do]. Don't edit code or create branches yet.

Check the remotes (moxie = org, origin = my fork). Read the code it touches on moxie/main. Tell me: the branch name (the same in my fork and the org), the scope, the acceptance tests, whether it needs a release switch (AGENTS.md "When a feature needs a switch"), any migration, and any permission keys. Then stop for my yes.
```

## B. Build an approved feature

```text
Build the approved plan [ORBIT-### and link, plan path]. Rules: AGENTS.md. Steps: fork-to-release.md, release lane, steps 1 to 2.

First give me the starting state in the "Report the starting state" format from claude-prompts.md. Make a worktree on [branch] from the latest moxie/main and create the same-named org branch at the same SHA (create-only). Build only the plan, with tests. Run npm run check and npm run build from app/ and tell me exactly what ran. Review the whole diff and list anything you'd change. Don't push or open a PR until I say so.
```

## C. Open PR #1

```text
Open PR #1 for [branch]: fork → same-named org branch, as pull-requests.md says. Check head and base, repository and branch. Fill Orbit's own template (git show moxie/main:.github/pull_request_template.md), titled in plain staff words. Show me the title, head, base and body first; push to origin and open it only on my yes. I review and merge it myself.
```

## D. Open PR #2

```text
PR #1 for [branch] has merged: [link]. Run the "only my commits" check from branch-sync.md, and if GitHub shows conflicts with staging, follow staging-conflicts.md first (release lane only). Then open PR #2 from the org branch into staging with the full body from pull-requests.md, including Production steps. Show it to me first; open it on my yes. No approval is needed; I merge it once the checks are green.
```

## E. Triage a production bug (read-only)

```text
Read AGENTS.md ("Hotfix lane") and bugfix-process.md. Look into [ORBIT-### and link, what's wrong] without editing anything. Check for duplicates and for a fix already on moxie/main. Tell me: how to reproduce it, the likely cause, the smallest fix, the regression test, its severity per app/src/lib/feedback/severity.ts, and which lane it takes. Then stop.
```

## F. Fix a hotfix

```text
Fix [ORBIT-### and link] in the hotfix lane, following fork-to-release.md, "Hotfix lane". Branch hotfix/[name] from the latest moxie/main in its own worktree, with the same-named org branch at the same SHA. Write the regression test first and show me it failing, then the fix and show me it passing. Run npm run check and npm run build. Tell me how to try it locally. Then, one yes at a time: push and open PR #1; after I merge it, give me the Vercel preview link and the steps to try (or say "Preview not testable: has a migration"); then PR #2 into main with the hotfix template. After I merge it, watch the back-merge until the fix is on staging.
```

## G. Check the weekly release (read-only)

```text
Run /release-check for the open staging → main release PR. Don't merge or approve anything.
```

## Report the starting state before editing

The format an agent uses before it changes anything. Unknowns stay "unknown".

```text
Ticket: ORBIT-### + link (or none)
Task and lane: feature | bug, release lane | hotfix lane
Org remote: moxie = Moxie-Pest-Control-Phoenix/moxie-portal (checked)
Fork remote: origin = <owner>/<repo> (checked)
Base: moxie/main @ <SHA>   (moxie/staging only with a reason you confirmed)
Worktree and branch: <path>, <branch>
Org branch: <branch> exists? points at <SHA>?
Next step: PR #<n> <head repo:branch> -> <base repo:branch>
Uncommitted changes, related open PRs: ...
Blockers / warnings: ...
```

## Final agent handoff format

The format an agent uses when it stops.

```text
Ticket: ORBIT-### + link (or none)
Lane: release | hotfix
Fork branch / worktree: <URL> / <path>
Org branch: <URL>
Base: moxie/main @ <SHA>
Links pasted on the ticket: Branches [...], Pull requests [...] (or still to do)
What changed: ...
Checks: passed [...], failed or not run [...] with reasons
PR #1 (fork -> org): <URL> / open | merged
PR #2 (org -> staging, or org hotfix -> main): <URL> / open | merged
Hotfix only: preview tested? yes / no / not testable (why); back-merge on staging? yes / waiting / sync-conflict
Migrations, release switch, production steps: ...
Open questions and risks: ...
```

[never]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#agents-never
