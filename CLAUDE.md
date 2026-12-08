# Orbit in-house how-tos: notes for coding agents

**The rules live in Orbit's `AGENTS.md`**, at the root of the Orbit repository (`Moxie-Pest-Control-Phoenix/moxie-portal`). Read it from the org main: `git show moxie/main:AGENTS.md`. When anything here seems to disagree with it, `AGENTS.md` wins; report the gap.

**This repository holds how-tos only:** step-by-step guides for the in-house team (fork → org branch → staging, the hotfix lane, conflicts, PR bodies). It has no rules of its own. Where a step depends on a rule, it links the `AGENTS.md` section instead of repeating it.

Start with [`docs/engineering/git-workflow/README.md`](docs/engineering/git-workflow/README.md), then [`fork-to-release.md`](docs/engineering/git-workflow/fork-to-release.md).

## Keeping this repository current

Update it with **every process or automation step**: when `AGENTS.md` changes, when the workflow skills change how work moves, and when a release automation stage goes live.

1. Edit the how-to steps that changed. Link rules; don't restate them.
2. Add one line to the log in [`ALIGNED.md`](ALIGNED.md) ("What changed in the process").
3. Re-stamp `ALIGNED.md` (the `AGENTS.md` blob and the skills' process-files hash), using the commands written there.

Starbase compares those stamps with the current `AGENTS.md` and skills; a mismatch means this repository needs a look.
