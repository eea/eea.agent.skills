# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-10 -->

## EEA repository conventions

- **Title.** Use Conventional Commits (`type(scope): description`) unless the repository's history shows another convention. Keep upstream's advice: say why the change matters, not how it is built.
- **Base branch.** Do not assume `main`, and do not assume the default branch either. Many EEA add-ons and projects have `master` as the default branch but take feature PRs on `develop`; release PRs then merge `develop` into `master`. Check where recent feature PRs were merged (`gh pr list --state merged --json baseRefName,title`) and target the same branch.
- **CHANGELOG.** If the repository has `CHANGELOG.md` and the change adds, removes, or alters behavior, add an entry before filing (harness rule MAND-09). If the repository uses a `skip-changelog` label for changes that need no entry, say so in the description.
- **Documentation.** Check whether `README.md`, `AGENTS.md`, or `docs/` need updating for the change (harness rule MAND-10).
- **Commits.** This skill files a PR. Committing still follows the harness rules: show `git status`, propose the commit message, and wait for the user's confirmation (MAND-01 to MAND-03), unless the user explicitly asked to commit and file without stopping.

## Tests and the Verification section

- Upstream's "`Tests kept: none` is fine" yields to the repository's gates. EEA repositories gate on Jenkins tests and SonarQube coverage; follow the `testing` skill. When the change touches code under a coverage gate, keep the regression test where the project's suite lives, and run the tests with the project's documented (usually Docker-based) command.
- Put proof in the Verification section as command and output, per the `technical-writing` skill.

## Harness mapping

- In OpenCode and Codex, use `gh` directly; upstream's T3 Code tools are optional.
