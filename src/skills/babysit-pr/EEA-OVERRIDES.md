# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-10 -->

## Checks in EEA repositories

- EEA repositories gate on Jenkins (reported to GitHub as commit statuses or checks), the SonarQube quality gate, and, for images, Trivy. Treat all three as required even when branch protection does not list them. Never bypass, skip, or disable them (harness rule SEC-04).
- Most EEA repositories have no Greptile or Macroscope. `pr-wait --until ready` waits for one of them to review the head, so in those repositories it never returns. Use `--until green`, then check unresolved threads and human reviews yourself.
- When Jenkins fails, read the build log through the link in the check. Tell repository failures apart from infrastructure flakes (agent offline, Docker Hub rate limit, proxy timeout) before changing code. Use the `quality-fixes` skill to repair real failures.
- Fixes follow the repository's testing bar, which in EEA repositories is the Jenkins and SonarQube coverage gate (see the `testing` skill), not "no permanent test by default".

## Merging

- Merge only when the user explicitly asked for it in this task (harness rule OPS-04). Otherwise report that the PR is ready.

## Running `pr-wait`

- `pr-wait` needs Python 3 and an authenticated `gh`. It uses `fcntl`, so it runs on Linux and macOS, not native Windows (use WSL).
- OpenCode has no Monitor tool. Run `pr-wait` as one long bash command with a timeout above the expected wait. If the bash tool's maximum timeout is shorter, use `--until any-change` and start it again after each event.
- In Codex, run it as one long command in the same way.
