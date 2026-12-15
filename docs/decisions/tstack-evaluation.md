# Decision: Port Selected tstack Skills as Frozen Forks

**Date:** 2026-12-10
**Decision Owner:** Antonio De Marinis
**Status:** Accepted

## Context

[tstack](https://github.com/t3dotgg/tstack) (MIT, by Theo Browne, author of T3 Code) is a set of ten skills for the pull request lifecycle: filing, babysitting, modernizing, taking over, multi-model review, and two autonomous end-to-end modes. The skills target Claude Code and Codex and use T3 Code tools (`watch_pull_request`, `delegate_task`) when they are available, falling back to native tools otherwise. Evaluated 2026-12-09 to decide which skills are generic enough to endorse for all EEA developers.

## Decision

Port six skills in one PR as frozen forks (upstream body unchanged except where noted, EEA deltas in `EEA-OVERRIDES.md`), pinned to revision `1a1d7b076a633d31a33b2f3b984b7f9a9351246d`:

- `leaving-pr-comments`, `file-pr`, `babysit-pr`, `modernize`, `takeover` — generic and self-contained as a set.
- `council` — included because cross-model review is allowed (see below). Its upstream description was enriched for trigger matching.

Not ported:

- `full-send`: merges autonomously and overrides project "ask first" rules for testing. Conflicts with OPS-04, MAND-03, and OPS-02.
- `full-stop`: never merges, but depends on `full-send` and `sol-loop`. Replaced by `ready-pr` (see Follow-up decisions).
- `sol-loop`: hardcoded to one model (GPT Sol). Replaced by `review-loop` (see Follow-up decisions).
- `catch-up`: authorizes closing PRs and depends on T3 Code's thread tools. Second wave, with an override that asks before closing.

## Cross-model review policy

Sending EEA source code to external model providers for review is allowed: most EEA code is open source or non-sensitive. Do not send secrets, credentials, personal data, or files marked confidential. Which providers a developer can use depends on their own subscriptions and on the EEA AI Gateway, so skills must not hardcode providers or models.

## EEA adaptations (binding for future tstack ports)

- Testing: upstream's "no permanent test by default" yields to the Jenkins and SonarQube coverage gate and the `testing` skill.
- Checks: Jenkins, SonarQube, and Trivy are the gate. Most EEA repositories have no Greptile or Macroscope, so `pr-wait` runs with `--until green`.
- Base branch: many EEA repositories have `master` as default branch but take feature PRs on `develop`. Target where recent feature PRs merged.
- Harness rules win over upstream autonomy: commit confirmation (MAND-01 to MAND-03) and no merge without an explicit request (OPS-04).

## Follow-up decisions (2026-12-12)

- `sol-loop` is replaced by `review-loop`, a provider-neutral rewrite (not a frozen fork, `upstream: null`). The reviewer is a strong model from another provider the developer can reach. Chosen over a one-member `council` because the round budget and severity rules keep the diff small.
- `full-stop` is replaced by `ready-pr`, an EEA-authored skill that takes a task to a ready-to-merge PR without merging. Decided:
  - Triggering `ready-pr` is the explicit confirmation for committing and pushing on the task's own branch, without asking per commit. It never pushes to `main`, `master`, `develop`, or release branches, and never merges.
  - It does not skip a project's "ask first" rules for test methods unless the project opts in through its `AGENTS.md`.
  - Trigger name `ready-pr`, because upstream's "full stop" also fires on an emphatic sentence ending, and `/ship` is already a Claude Code command.
- `catch-up` stays out of this repo; it serves heavy agent-thread users more than most EEA developers.

## Gotchas Discovered

- `pr-wait` uses `fcntl`, so it does not run on native Windows.
- `pr-wait --until ready` never returns in a repository without Greptile or Macroscope.

## Related

- `catalog.yaml` — six new entries
- `src/skills/{leaving-pr-comments,file-pr,babysit-pr,modernize,takeover,council}/`
- `CHANGELOG.md` — 2026-12-10 entry
- Upstream: https://github.com/t3dotgg/tstack (MIT)
