# Aligned with
AGENTS.md blob: a5057bfb1d87a9306a394aa533dba752456db901
(From the `docs/agents-release-process` branch of Orbit, not yet on `moxie/main`. Re-stamp from `moxie/main` once that PR ships: `git -C <orbit checkout> rev-parse moxie/main:AGENTS.md`. This one was taken with `git -C <orbit checkout> rev-parse HEAD:AGENTS.md` on that branch.)

Skills process files: 8d7e8587e5bba205d6ed2db29b83b40375c15171836cb2bc59f176aa000ae6c6
(sha256 over the process files listed in the skills repo's `common/skills/workflow-common/process-sync.md`, joined in that order, from the `feature/release-process-update` branch at c25b234. Recompute from the skills repo root:)

```bash
cat common/skills/workflow-common/git-workflow.md \
    common/skills/workflow-common/status-json.md \
    tools/skills/orbit-ship/SKILL.md \
    tools/skills/orbit-ship/pr-body.md \
    tools/skills/orbit-ship/preflight.py \
    bugfix/skills/bugfix/SKILL.md \
    bugfix/skills/bugfix/levels.md \
    bugfix/skills/bugfix/triage.md \
    feature/skills/feature-spec/workflow-gates.md \
    feature/skills/feature/SKILL.md \
  | shasum -a 256
```

Checked: 2026-12-08 (AGENTS.md at 9dfa06588, skills at c25b234)

## What changed in the process
- v1.14.0 (Mon Dec 7, 2026): stage 0 — release PR opened by hand; before-deploy migrations applied by hand from a laptop; the tag, release notes and back-merge bots arrive with this release (hand fallback); staging refreshed by hand after the release; the release PR approved by someone other than its author.
- v1.14.0 (Mon Dec 7, 2026): these how-tos rewritten to match: no rules of their own (each links an `AGENTS.md` section), PR #2 into staging needs no approval, the release lane's job ends when PR #2 merges, the hotfix lane (preview test, back-merge) added, the old PR template and sync workflow removed.
- v1.15.0 (Mon Dec 14, 2026): stage 1 — the bot opens the release PR at the Thursday cut-off and refreshes it as staging moves; before-deploy migrations still by hand, after a status check; tag, notes and back-merge by the bot; staging refresh still by hand for one or two cycles; release-route checks required. (planned)
- December hold / January: stage 2 — before-deploy migrations run by a CI job on the release PR, behind an environment approval; the staging refresh is started by the release-tag workflow. (planned)
- Later: stage 3 — migrations fully in CI; the bot also drafts the "What's new" announcement; staging refresh automatic; switch go-lives only from the Switches screen. (planned)
