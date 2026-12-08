# Orbit git workflow: in-house how-tos

**The rules are in Orbit's [`AGENTS.md`][agents].** This folder only says how to do things, step by step, for the in-house team. Each rule a step depends on is a link to its `AGENTS.md` section. If a how-to and `AGENTS.md` disagree, `AGENTS.md` wins, and this folder needs fixing.

This repository is updated with every process or automation step. [`ALIGNED.md`](../../../ALIGNED.md) records which `AGENTS.md` and which skills it was last checked against, and a one-line log of each process change.

## The two lanes in one picture

```text
Release lane (features, and bugs that are not critical or high on production)

  moxie/main ──► fork branch ──PR #1──► same-named org branch ──PR #2──► staging
                 (you code here)        (you self-review, merge)  (you merge once
                                                                    checks pass)
                                                        job ends here ┘
  Thursday 5 pm: the release bot opens staging ──► main; Vignesh approves (Raj when Vignesh is out); Monday 12 pm it ships.

Hotfix lane (a critical or high bug on production)

  moxie/main ──► fork hotfix/… ──PR #1──► org hotfix/… ──PR #2──► main
                 (test locally)           (test its Vercel preview)  (hotfix template)
                                          back-merge bot: main ──► staging
                                                        job ends here ┘
```

Holidays and the Dec 22–Jan 3 freeze move these times. The rules behind the picture: [How a change reaches production][how], [Branches][branches], [Hotfix lane][hotfix].

## Read in this order

1. [`fork-to-release.md`](fork-to-release.md): both lanes end to end, with commands.
2. [`feature-process.md`](feature-process.md) or [`bugfix-process.md`](bugfix-process.md): how a `/feature` or `/bugfix` job moves and where it ends.
3. [`pull-requests.md`](pull-requests.md): opening PR #1, PR #2 and a hotfix PR #2 with Orbit's own templates.
4. [`branch-sync.md`](branch-sync.md): keeping a branch in step with `main` and `staging`, and the "only my commits" check.
5. [`staging-conflicts.md`](staging-conflicts.md): when PR #2 conflicts with `staging`, and when the back-merge bot's PR gets `sync-conflict`.
6. [`claude-prompts.md`](claude-prompts.md): prompts to give a coding agent, and the starting-state and handoff report formats.

Pointers kept for old links: [`release-and-migrations.md`](release-and-migrations.md), [`agent-rules.md`](agent-rules.md), [`branch-naming.md`](branch-naming.md).

## Remotes

These how-tos call the org repo `moxie` and your fork `origin`, as the team's clones do. Check with `git remote -v`: `moxie` must point to `Moxie-Pest-Control-Phoenix/moxie-portal`, `origin` to your own fork. If your clone names them differently, swap the names in the commands.

[agents]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md
[how]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#how-a-change-reaches-production
[branches]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#branches
[hotfix]: https://github.com/Moxie-Pest-Control-Phoenix/moxie-portal/blob/main/AGENTS.md#hotfix-lane
