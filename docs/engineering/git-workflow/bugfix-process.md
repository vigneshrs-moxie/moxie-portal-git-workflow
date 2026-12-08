# How a bug job moves

A bug takes one of two lanes. The git steps for both are in [`fork-to-release.md`](fork-to-release.md); this page is the order of work around them, as a `/bugfix` job runs it.

## Which lane

| The bug | Lane | Branch | PR #2 goes into |
| --- | --- | --- | --- |
| Critical or high, and on production | Hotfix | `hotfix/orbit-<n>-<slug>` from `moxie/main` | `main` |
| Anything else (lower severity, or only on staging) | Release | `fix/orbit-<n>-<slug>` from `moxie/main` | `staging` |

Severity is Portal Feedback's, defined in `app/src/lib/feedback/severity.ts`. The rule, including what to do when unsure: [Hotfix lane][hotfix]. Triage confirms the lane in one line; a bug only on staging is always the release lane.

## The stages

| # | Stage | What happens | You |
| --- | --- | --- | --- |
| 1 | Triage | Reads the ticket, checks for duplicates and fixes already on `main`, proposes the level and the lane | answer, approve |
| 2 | Reproduce | A failing test that shows the bug (L2, L3) | — |
| 3 | Diagnose | `diagnosis.md`: the cause, the smallest fix, the regression test, what else it touches | approve |
| 4 | Fix | Regression test red first, then the fix, then green, one commit each | — |
| 5 | Verify and review | `npm run check`, `npm run build`, the regression test; review lenses | try it, if the job asks you to |
| 6 | PRs | The lane's PR #1 and PR #2 (below) | self-review and merge |

Levels: L0 is one build; L1 a short diagnosis card; L2 adds a real reproduction; L3 adds a second look. A hotfix is never L0. Three honest exits come before any fix: not a bug (switch to `/feature`), already fixed, can't reproduce.

## Release lane: where it ends

PR #1 (fork → same-named org `fix/…`), then PR #2 into `staging`. **The job is done when PR #2 merges.** The fix ships at the next Monday release. After Thursday's 5 pm cut-off, staging takes only fixes for work already on it until the Monday release; holidays move the cut-off ([How a change reaches production][how]).

## Hotfix lane: the steps and where it ends

1. **Regression test first:** it fails before any fix is written ([Hotfix lane][hotfix]).
2. **Test locally:** checks, build, regression test, and you try the fix on your computer. A hotfix with a migration is tested only here, on a fresh local copy of production ([`fork-to-release.md`](fork-to-release.md#3-test-locally)).
3. **PR #1:** fork `hotfix/…` → same-named org `hotfix/…`. You merge it.
4. **Test the org branch's Vercel preview** (skipped for a hotfix with a migration) ([`fork-to-release.md`](fork-to-release.md#5-test-the-org-branchs-vercel-preview)).
5. **PR #2:** org `hotfix/…` → `main` with the hotfix template ([`pull-requests.md`](pull-requests.md#hotfix-pr-2-org-hotfix-branch--main)). You review it and merge it. A before-deploy migration ships in two merges, migration first ([`fork-to-release.md`](fork-to-release.md#6-pr-2-org-hotfix--main)).
6. **After the merge:** `/release-check after`, and try the fix on production.
7. **The back-merge:** the bot brings `main` into `staging`. **The job ends once the hotfix merge commit is on `staging`** (with two merges, the second). Until then Starbase shows it waiting on the back-merge. A `sync-conflict` or failed CI on the bot's PR keeps the job open: [`staging-conflicts.md`](staging-conflicts.md#when-the-back-merge-gets-sync-conflict).

A hotfix branch that conflicts with `main` takes `moxie/main` in. What a hotfix branch may never take in, and what to do with a release-lane branch that turns out to need the hotfix lane: [Taking staging into a branch][take-staging].

[take-staging]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#taking-staging-into-a-branch
[hotfix]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#hotfix-lane
[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
