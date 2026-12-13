# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-12 -->

## Reviewer route

- Sending EEA code to an external provider for review is allowed: most EEA source code is open source or non-sensitive. Do not send secrets, credentials, personal data, or files the repository marks as confidential. If the change involves such material, ask the user first.
- "Models this developer can reach" means their own provider subscriptions and the models exposed through the EEA AI Gateway. Report which route the reviewer used.

## Testing bar

- EEA repositories gate on Jenkins tests and the SonarQube coverage gate (see the `testing` skill). A behavior change under a coverage gate needs a test in the project's suite; a reviewer asking for one is a should, not a nit. Tell the reviewer this in the round 1 brief.
- "The checks that cover the change" are the project's documented test and lint commands, usually Docker-based and identical to Jenkins.

## Base branch

- Many EEA repositories take feature PRs on `develop` while the default branch is `master`. Use the branch recent feature PRs targeted as the base (see the `file-pr` override).
