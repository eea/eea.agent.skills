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
- `full-stop`: never merges, but depends on `full-send` and `sol-loop`. A candidate for an EEA-authored variant that stops at the Jenkins and SonarQube gate.
- `sol-loop`: hardcoded to one model (GPT Sol). A candidate for a provider-neutral "second-opinion loop".
- `catch-up`: authorizes closing PRs and depends on T3 Code's thread tools. Second wave, with an override that asks before closing.

## Cross-model review policy

Sending EEA source code to external model providers for review is allowed: most EEA code is open source or non-sensitive. Do not send secrets, credentials, personal data, or files marked confidential. Which providers a developer can use depends on their own subscriptions and on the EEA AI Gateway, so skills must not hardcode providers or models.

## EEA adaptations (binding for future tstack ports)

- Testing: upstream's "no permanent test by default" yields to the Jenkins and SonarQube coverage gate and the `testing` skill.
- Checks: Jenkins, SonarQube, and Trivy are the gate. Most EEA repositories have no Greptile or Macroscope, so `pr-wait` runs with `--until green`.
- Base branch: many EEA repositories have `master` as default branch but take feature PRs on `develop`. Target where recent feature PRs merged.
- Harness rules win over upstream autonomy: commit confirmation (MAND-01 to MAND-03) and no merge without an explicit request (OPS-04).

## Gotchas Discovered

- `pr-wait` uses `fcntl`, so it does not run on native Windows.
- `pr-wait --until ready` never returns in a repository without Greptile or Macroscope.

## Related

- `catalog.yaml` — six new entries
- `src/skills/{leaving-pr-comments,file-pr,babysit-pr,modernize,takeover,council}/`
- `CHANGELOG.md` — 2026-12-10 entry
- Upstream: https://github.com/t3dotgg/tstack (MIT)
