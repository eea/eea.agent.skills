# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-10 -->

## EEA repositories

- Use the PR's actual base branch. Many EEA add-ons and projects take feature PRs on `develop` while their default branch is `master`, so compare against the PR's base, not the default branch.
- "The repository's focused checks" means the project's documented test and lint commands, which in EEA repositories are usually Docker-based and mirror Jenkins (see the `testing` skill). If they cannot run locally, say so and rely on the Jenkins run after the push.
- For Plone and Volto, check whether the base moved to a new Plone, Volto, or Node major since the PR diverged. A clean rebase onto a new major often hides a conceptual conflict (changed APIs, removed components, renamed registries); check it against the `plone-backend-developer` or `plone-frontend-developer` skill.
