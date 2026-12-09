# How a feature job moves

A feature goes through the release lane, always: fork → same-named org branch (PR #1) → `staging` (PR #2). It never takes the hotfix lane. The git steps are in [`fork-to-release.md`](fork-to-release.md); this page is the order of work around them, as a `/feature` job runs it in Starbase or from the terminal.

## The stages

| # | Stage | What happens | You |
| --- | --- | --- | --- |
| 1 | Clarify | Up to five questions that would change what gets built. One is always whether the feature needs a release switch | answer, or "use your recommendations" |
| 2 | Spec | The product spec: who, what, acceptance criteria | approve |
| 3 | Screens | Wireframes or a prototype, when the feature has screens | pick options, approve |
| 4 | Plan | Investigation, then the implementation plan, test plan, acceptance list and dev tests | approve |
| 5 | Build | The branch from `moxie/main` in its own worktree, the same-named org branch, one commit per plan step | — |
| 6 | Checks and review | `npm run check`, `npm run build`, the tests; review lenses; one fix round | try it, if the job asks you to |
| 7 | PR #1 | Fork → same-named org branch, short body | self-review and merge |
| 8 | PR #2 | Org branch → `staging`, full body with how to test | merge once checks are green |

The job's level (L0 to L3) decides which stages run: L0 is one build, L1 a quick plan, L2 and L3 the full list. Every stage that runs waits for your yes before the next one starts.

## Decisions to make early

- **Release switch** (at clarify): [When a feature needs a switch][when-switch]. A yes adds the catalogue entry and its `V1_DEFAULTS` line, the `isFeatureEnabled` / `entitiesWithFeatureOn` checks, an off test and an on test, and the key under the PR's `## Release switch` ([How a switch works][how-switch]).
- **Starting point:** `moxie/main`. Only when the work needs something that is only on staging is `moxie/staging` proposed, with a reason, for you to confirm ([Starting a branch][start]).
- **Migrations:** made with `npm run db:new -- <name> --before|--after`, tested on your local database ([Migrations][migrations]).
- **Permissions:** new access rules declare their permission keys in the spec ([Permissions][permissions]).

## Where it ends

**The job is done when PR #2 merges into `staging`.** There is no staging-QA or release stage in the job. Afterwards Starbase keeps one read-only line on the job, "Ships in v1.15.0 (Mon Dec 14)", which becomes "Live in v1.15.0" once that release's tag holds the merge.

What happens after, outside the job:

- **Stakeholder testing:** on staging. For a feature with a switch, the `uat-guide` skill writes the stakeholder's testing guide; they approve verbally or in Pronto and pick the go-live Monday.
- **The release:** the bot's Thursday release PR, approved by you (Raj when you are out), shipped Monday ([`fork-to-release.md`](fork-to-release.md#after-pr-2-the-weekly-release)).
- **Go-live:** the switch is turned on in Admin → Switches after the chosen Monday's deploy ([Switches rely on the default][switch-default]).
- **Removing the switch:** when the Switches screen shows **Ready to remove**, a small code change by its owner ([How a switch works][how-switch]).

## If something changes along the way

- **PR #2 conflicts with staging:** [`staging-conflicts.md`](staging-conflicts.md).
- **Changes asked for on PR #2:** a follow-up PR #1 ([`pull-requests.md`](pull-requests.md#follow-up-pr-1-changes-asked-for-on-pr-2)).
- **A bug found on staging in your feature:** fix it on the same branch, through PR #1 and PR #2 again. It is not a hotfix ([Hotfix lane][hotfix]).

[start]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#starting-a-branch
[hotfix]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#hotfix-lane
[migrations]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#migrations
[when-switch]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#when-a-feature-needs-a-switch
[switch-default]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#switches-rely-on-the-default
[how-switch]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-switch-works
[permissions]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#permissions
