# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-12 -->

## Harness rules

- Saying "ready-pr" is the explicit confirmation that harness rules MAND-01 to MAND-03 require, for commits and pushes on this task's own branch only. Still scan for secrets before each commit (MAND-07), and still run the project's tests before calling the work complete (MAND-06).
- Never merge (OPS-04), even when the user's earlier messages in the session asked to merge something else. A merge needs a new, explicit request after the handoff.
- Never modify CI/CD configuration (`.github/workflows/`, `Jenkinsfile`) to make the gate pass, unless the task itself is a CI change the user asked for (OPS-01).

## Gate and tests

- The quality gates are Jenkins, the SonarQube quality gate, and Trivy for images. Treat all three as required. Never bypass or disable them (SEC-04).
- Prove changes with the project's documented test command, usually Docker-based and identical to Jenkins (see the `testing` skill). Behavior changes under a coverage gate keep their test in the project's suite.
- Update `CHANGELOG.md` when the change qualifies (MAND-09) and check the docs (MAND-10) before filing.

## Branches

- Many EEA repositories have `master` as the default branch and take feature PRs on `develop`. Target the branch recent feature PRs targeted, and never push to either.
