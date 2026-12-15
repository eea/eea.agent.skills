# Changelog

All notable changes to this repository are documented here.

This project uses **date-based versioning** (YYYY-MM-DD) rather than semantic versioning. Entries are ordered newest-first.

---

## 2026-12-12 — Add ready-pr Skill

### Added
- `ready-pr` — takes a task through implementation, proof, cross-model review, PR filing, and CI follow-up, then stops at the user's merge gate. Adapted from `full-send` and `full-stop` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT) at `1a1d7b0`.
- `catalog.yaml` entry and `README.md` skills table row.

### Why
Combines the useful end-to-end workflow from `full-send` and `full-stop` without autonomous merging or overriding project test-method rules. The explicit `ready-pr` trigger authorizes commits and pushes only on the task's own branch.

### Notes
- Not a frozen fork: `upstream` is `null` in the catalog and there is nothing to re-sync. Attribution is in the skill and the catalog notes.
- EEA overrides require Jenkins, SonarQube, and Trivy gates, plus the repository's documented test and coverage rules.

---

## 2026-12-12 — Add review-loop Skill

### Added
- `review-loop` — one reviewer model from a different provider reviews a change in a budgeted loop (default 3 rounds, up to 5 for security, auth, data loss, or concurrency), grades findings as blocker, should, or nit, keeps a findings ledger, and stops when both agents agree or a dispute goes to the user. Adapted from `sol-loop` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT) at `1a1d7b0`.
- `catalog.yaml` entry and `README.md` skills table row.

### Why
`council` (three reviewers) is for big decisions. A single-reviewer loop is cheap enough to run on every PR, and its round budget and severity rules keep review from growing the diff. Upstream `sol-loop` is hardwired to GPT Sol and T3 Code, so it is rewritten rather than forked.

### Notes
- Not a frozen fork: `upstream` is `null` in the catalog and there is nothing to re-sync. Attribution is in the skill and the catalog notes.
- The EEA override treats a missing test for a behavior change under the SonarQube coverage gate as a should, not a nit.

---

## 2026-12-10 — Add Six tstack Pull Request Workflow Skills

### Added
- Six new skills under `src/skills/` from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT, by Theo Browne) at revision `1a1d7b076a633d31a33b2f3b984b7f9a9351246d`, per `docs/decisions/tstack-evaluation.md`:
  - `leaving-pr-comments` — attribution note, secrets check, and direct style for every GitHub comment an agent posts on the user's behalf
  - `file-pr` — concise PR that leads with the problem and carries a Verification section
  - `babysit-pr` — watch a PR through CI and review bots with one watcher and fix real findings; ships `scripts/pr-wait` via `COMPANION-FILES.txt`
  - `modernize` — bring an old PR up to date, deciding MODERNIZE, REWORK, or CLOSE before pushing
  - `takeover` — finish someone else's PR, branch, or agent thread while keeping their credit
  - `council` — parallel review by strong models from different providers, looping until they agree
- Each skill ships `EEA-OVERRIDES.md` and `metadata.json`; `catalog.yaml` entries and `README.md` skills table rows for all six.

### Why
EEA had no skills for the pull request lifecycle after the code is written. These six are generic, self-contained as a set (every cross-skill reference resolves inside it), and work in Claude Code, Codex, and OpenCode, with T3 Code tools used only when present.

### Notes
- The EEA overrides replace upstream's "no permanent test by default" stance with the Jenkins and SonarQube coverage gate, map checks to Jenkins, SonarQube, and Trivy, add develop-vs-master base selection and CHANGELOG checks, and keep the harness rules on commit confirmation and merging (MAND-03, OPS-04).
- `babysit-pr`: `pr-wait --until ready` waits for Greptile or Macroscope, which most EEA repositories do not have; the override says to use `--until green`.
- `council` members depend on what the developer has (provider subscriptions or the EEA AI Gateway). Cross-model review of EEA code by external providers is allowed, except for secrets, personal data, or files marked confidential.
- Not ported: `full-send` (autonomous merge conflicts with OPS-04 and MAND-03), `full-stop` and `sol-loop` (candidates for an EEA variant), `catch-up` (second wave).

---

## 2026-12-08 — Sync upstream skill sources

### Changed
- Fast-forwarded `main` to `origin/main` at `2e5fd09`.
- Compared all 19 upstream-backed skills with their source repositories' current default branches and recorded the exact source revisions in `catalog.yaml`.
- Refreshed stale skill instructions and companion references, including Docker, React view transitions, Web Design Guidelines, `grill-me`, `handoff`, and Caveman. `security-audit` already matched upstream.
- Updated Web Design Guidelines to upstream version `1.1.0` and bundled the upstream `grilling`, `ultracave`, and `megacave` procedures into the existing single-skill packages where current upstream now delegates to sibling skills.
- Kept EEA skill names and normalized frontmatter; omitted upstream-only invocation hints that do not meet this repository's Agent Skills conventions.

### Upstream revisions
- `cursor/plugins`: `faa9c56d0f8034ef75948c7f0dc411ff2d950251`
- `vercel-labs/agent-skills`: `5a37a6329fbad3666c3207392a6a7c0110e92efb`
- `sickn33/antigravity-awesome-skills`: `595eabf38537b79382c29f56f585cfc69e9052c9`
- `mattpocock/skills`: `9169c92c5e536f285f006f878095963b4afc675e`
- `cloudflare/security-audit-skill`: `c1c8a8c1471069fb0e188eeaff69b8e8db6564a8`
- `JuliusBrussee/caveman`: `c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97`

---

## 2026-11-19 — Add Codex Support

### Added
- Codex detection, `--agent codex` installation, and verification. Existing global Codex instructions are preserved; merged skills use `~/.agents/skills`.
- Codex `--update` refreshes EEA-managed skills after a repository update and stores backups outside Codex's skill discovery directory.
- Codex setup profile and bootstrap documentation.

### Changed
- EEA overrides for ported skills now map generated skill paths and agent-specific transcript/delegation instructions to Codex.

### Fixed
- Re-running the Codex install relinks an existing EEA instruction link to the current checkout instead of copying the harness into `~/.codex/AGENTS.md`, and an existing EEA reference is detected without comparing checkout paths, so repeated runs no longer append duplicate harness sections.
- A broken `~/.codex/AGENTS.md` or `AGENTS.override.md` symlink is replaced by a fresh link instead of stopping the install before skills are copied.
- Codex profile and bootstrap docs describe the global harness link, skill backup location, and relink behavior.

---

## 2026-11-18 — Add Three pstack Skills (Principles, Decision Trail, Verification Generator)

### Added
- Three new skills under `src/skills/` from [cursor/plugins](https://github.com/cursor/plugins) `pstack` (MIT, v0.15.43) as of 2026-11-18, per the second step of `docs/decisions/pstack-evaluation.md`:
  - `engineering-principles` — the 24 pstack principle skills consolidated into one skill: inline index plus 24 leaf files (`principle-<title>.md`, rule text byte-identical to upstream) distributed via the `COMPANION-FILES.txt` manifest
  - `show-me-your-work` — append-only TSV decision trail for long or unattended work with a cross-model audit of the trail; ships `references/decision-log-template.tsv` and `scripts/log.sh`
  - `create-verification-skill` — generates a project-local `verify-<app>` skill (surface/run/drive/observe/isolate interview, plus a seeded feature map); ships `references/feature-map-example/`
- Each skill ships `EEA-OVERRIDES.md` and `metadata.json`.
- `scripts/build.sh`: create the destination subdirectory for each companion file listed in a `COMPANION-FILES.txt` manifest, so companions can live in subdirectories (`scripts/log.sh`). No behavior change for flat manifests.
- `catalog.yaml` entries and `README.md` skills table rows for all three skills.

### Why
PR 1 (the six self-contained quick wins) is merged. This PR lands the second tier: the engineering-principles layer (consolidated so the catalog does not grow by 24), the auditable decision trail for unattended work, and the generator that gives EEA projects a scripted "drive the real app, capture evidence" harness.

### Notes
- `engineering-principles` is a consolidation, not a plain frozen fork: the single-skill form with an inline index is an EEA choice; upstream ships 24 separate skills. The index text is upstream's (from `poteto-mode`), the leaf files are upstream rule text unchanged.
- `create-verification-skill` section 5 points at `/maintain-verification-skill`, which is not ported; the EEA override says to note manual feature-map re-checks until it is. The override also re-maps the generated-skill path from `.cursor/skills/` to `.opencode/skills/`.
- `show-me-your-work`'s body names Cursor's `agent-transcripts/` directory; the EEA override re-maps the transcript audit to OpenCode sessions.

---

## 2026-11-18 — Add Six pstack Ported Skills (Quick Wins)

### Added
- Six new skills under `src/skills/`, frozen forks of [cursor/plugins](https://github.com/cursor/plugins) `pstack` (MIT, v0.15.43) as of 2026-11-18:
  - `unslop` — cut AI tells from writing; stable rule-id catalog (new `writing` category)
  - `technical-writing` — layered standard: Diátaxis + Google developer style + STE + Global English, for docs, RFCs, readmes, PR descriptions, commit messages (new `writing` category)
  - `benchmark-checklist` — vet a measured performance number (limiter, tuning, arithmetic limits, errors, repeatability, end-to-end relevance) before reporting or acting on it
  - `tdd` — failing-test-first bug-fix cadence with explicit guardrails for when a test is impractical
  - `blast-radius` — find what a change breaks beyond the diff; prove the one safety fact by running code, five-level certainty ladder
  - `correct` — find repeat agent mistake classes and fix each at the highest level that works (architecture, types, lint, test, docs last)
- Each skill ships with `EEA-OVERRIDES.md` (EEA context: changelog/PR conventions, Docker/Jenkins measurement parity, Plone/Volto blast-radius hotspots, AGENTS.md rule-table location) and `metadata.json`.
- `catalog.yaml` entries for all six skills.
- `README.md` skills table rows for all six skills.

### Why
`pstack` (by Lauren Tan, Cursor + React core team) is a rigorous-engineering skill set. This is the first of a three-PR port: the six skills chosen are self-contained, fill gaps no existing EEA skill covers (writing style, measurement vetting, failing-test cadence, change-risk proof, mistake elimination), and are small enough to review easily. Later PRs: consolidated engineering-principles skill, `show-me-your-work`, `create-verification-skill`; then the rigor-mode playbooks, `interrogate`, and `how`/`why`.

### Notes
- Upstream bodies are byte-identical to pstack v0.15.43 (verified by diff). Frontmatter is normalized to `name` + `description` per repo convention (handoff precedent): the Cursor-only `disable-model-invocation` field is removed, and descriptions are enriched where the upstream ones were too thin for trigger matching (`unslop`, `tdd`).
- `benchmark-checklist`'s "Other perf material" section and `blast-radius`'s `how`/`why` mention reference pstack skills/playbooks that are not yet ported (planned in later PRs); the references are descriptive, not links.
- EEA-specific deltas live only in `EEA-OVERRIDES.md`; the org-wide harness is untouched.
- Decision record: `docs/decisions/pstack-evaluation.md` (port sequence, binding porting conventions, and the `catalog.yaml` unquoted-colon gotcha that failed the first CI run).

---

## 2026-11-16 — Add Security Audit Skill

### Added
- New `security-audit` skill (`src/skills/security-audit/`), a frozen fork of [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT) as of 2026-11-16:
  - `SKILL.md` (upstream, unmodified): six-phase audit workflow — reconnaissance, coverage-led hunting, candidate validation, structured output, independent record verification, target-neutral reporting
  - 19 companion files distributed beside `SKILL.md`: phase prompts (`RECONNAISSANCE.md`, `HUNTING.md`, `ATTACK-CLASSES.md`, domain companions), `report-schema.json`, and the zero-dependency Node.js validators (`validate-findings.cjs`, `validate-coverage-ledger.cjs`) with their test suites
  - `COMPANION-FILES.txt` manifest consumed by `scripts/build.sh`
  - `EEA-OVERRIDES.md` with EEA-specific patterns (confidential finding handling, Docker-based compliant sandbox, EEA project context)
  - `metadata.json` with skill index data
- `scripts/build.sh`: copies companion files listed in a skill's `COMPANION-FILES.txt` into the merged `skills/<name>/` output. No behavior change for existing skills (none have a manifest).
- `catalog.yaml` entry for `security-audit` (new `security` category)

### Why
EEA projects need an agent skill that finds logic and trust-boundary vulnerabilities beyond what dependency and image scanners cover, with independently verified, machine-readable findings. This skill is the single-repo seed of Cloudflare's vulnerability-discovery harness and is MIT-licensed.

### Notes
- Upstream `SKILL.md` is ~190 lines (~17 KB), above the 5k-token soft limit; CI will warn on token count. The body is the upstream's, and the skill's design keeps the heavy phase prompts in companion files that load only when used.
- Tested at addition: upstream validator suites (65 tests) pass, `agentskills` spec validation passes, and a guided audit of a seeded vulnerable sample produced correctly classified findings (confirmed / needs_validation / rejected) that pass the skill's `validate-findings.cjs`.

---

## 2026-09-27 — Document OpenCode Single-Source Harness Wiring Decision

### Added
- `docs/decisions/opencode-harness-single-source.md`: records the decision that OpenCode receives the EEA harness solely via the `~/.claude/CLAUDE.md` symlink (Claude Code compatibility), with no EEA harness/rules URLs in `opencode.json` `instructions`. Documents the installer ordering gap: on a fresh install `install_opencode` runs before `install_claude`, so the harness URL is merged into `opencode.json` even though the CLAUDE.md symlink will also supply the harness — the harness loads twice and `verify.sh` flags the duplication. The installer fix (detect an existing CLAUDE.md harness symlink before merging, or reorder the install steps) is deferred to a later phase.

### Why
A real global install on a machine with both OpenCode and Claude Code ended up with the harness injected twice into LLM context (merged URLs + CLAUDE.md compatibility path). This decision records the accepted single-source wiring and the known installer gap so the follow-up fix has full context without re-deriving it.

---

## 2026-09-18 — Add Plone Frontend Developer Skill

### Added
- New `plone-frontend-developer` skill (`src/skills/plone-frontend-developer/`):
  - `SKILL.md` with a generic Plone/Volto frontend workflow for any EEA project or add-on
  - `references/volto-project-layouts.md` covering the legacy add-on, Cookieplone add-on, and Cookieplone project generations
  - `EEA-OVERRIDES.md` with EEA-wide frontend policy (supported Volto versions, `@eeacms` add-ons, Jenkins release)
  - `metadata.json` with skill index data
- `catalog.yaml` entry for `plone-frontend-developer`

### Why
The skill previously described only the `eea-website` layout. It is now generic
across EEA Plone/Volto projects and discovers the project layout and commands
instead of hardcoding paths.

---

## 2026-09-18 — Add Plone Backend Developer Skill

### Added
- New `plone-backend-developer` skill (`src/skills/plone-backend-developer/`):
  - `SKILL.md` with a generic Plone 6 backend workflow for any EEA project
  - `references/plone-project-layouts.md` covering the buildout (`develop/`) and container-based generations
  - `EEA-OVERRIDES.md` with EEA-wide backend policy (Plone version, RelStorage, Jenkins release)
  - `metadata.json` with skill index data
- `catalog.yaml` entry for `plone-backend-developer`

### Why
The skill previously described only the `eea-website` backend layout. It is now
generic across EEA Plone projects and discovers the project build system and
commands instead of hardcoding paths.

---

## 2026-09-18 — Add Volto Cypress Writer Skill

### Added
- New `volto-cypress-writer` skill (`src/skills/volto-cypress-writer/`):
  - `SKILL.md` with a generic Plone/Volto Cypress workflow that discovers the project `specPattern`, helper layout, and commands
  - `EEA-OVERRIDES.md` with EEA-wide Cypress policy (Volto version matrix, CI targets, local reproduction)
  - `metadata.json` with skill index data
- `catalog.yaml` entry for `volto-cypress-writer`

### Why
The skill previously hardcoded the `eea-website` layout (`frontend/src/addons`, `cypress/e2e`). It is now generic across EEA Volto generations, which use different spec directories (`cypress/e2e` vs `cypress/tests`), add-on locations, and test runners.

---

## 2026-09-18 — Add Caveman Skill

### Added
- New `caveman` skill (`src/skills/caveman/`): frozen fork of the upstream caveman communication-mode skill, with a placeholder `EEA-OVERRIDES.md` and `metadata.json`.
- `catalog.yaml` entry for `caveman`

### Why
Brings the token-efficient communication mode into the EEA harness so it is installed for every EEA developer and agent. No EEA-specific overrides are needed.

---

## 2026-09-18 — Add Grill Me Skill

### Added
- New `grill-me` skill (`src/skills/grill-me/`): frozen fork of the upstream plan/design interview skill, with a placeholder `EEA-OVERRIDES.md` and `metadata.json`.
- `catalog.yaml` entry for `grill-me`

### Why
Brings the plan stress-testing workflow into the EEA harness so it is installed for every EEA developer and agent. No EEA-specific overrides are needed.

---

## 2026-09-18 — Add Handoff Skill

### Added
- New `handoff` skill (`src/skills/handoff/`): frozen fork of the upstream context-handoff skill, with a placeholder `EEA-OVERRIDES.md` and `metadata.json`.
- `catalog.yaml` entry for `handoff`

### Changed
- Removed the upstream `argument-hint` frontmatter field, which the Agent Skills specification rejects (`agentskills validate` failed before this change).

### Why
Brings the session-handoff workflow into the EEA harness so it is installed for every EEA developer and agent. No EEA-specific overrides are needed.

---

## 2026-08-07 — Fix PR #1 Review Findings and Refocus the Testing Skill

### Fixed
- `catalog.yaml`: was committed with a literal `NNNN|` line-number prefix on every line (looked like unedited `cat -n` output); stripped, now parses as valid YAML.
- Bind-mount vs. Docker-outside-of-Docker contradiction: `testing/SKILL.md` and its `docker-test-parity.md` reference recommended `docker run -v "$PWD:/workspace" ...` for local reproduction, which silently produces an empty directory on EEA Jenkins `docker-host` agents. Both now build parity commands around source already baked into the image via `COPY . .`, so the same command genuinely works in both places instead of only looking like it does.
- `jenkins-pipeline`'s `upstream` in `metadata.json`/`catalog.yaml` claimed `aj-geddes/useful-ai-prompts` while `eeaspecific: true` and the content is fully rewritten; set to `null` and reworded the `SKILL.md` frontmatter/notes to describe it as EEA-original, consistent with `code-quality`/`quality-fixes`.
- `catalog.yaml` was missing an entry for the `testing` skill entirely; added one.
- `pom.xml` on a Java/Maven test repo never declared `org.sonarsource.scanner.maven:sonar-maven-plugin`, so `mvn sonar:sonar`'s bare-prefix resolution depended entirely on whichever Jenkins node/container ran the build having that plugin group registered in its own ambient `~/.m2/settings.xml` — confirmed via two real, otherwise-identical Jenkins builds where one succeeded and the next failed with `No plugin found for prefix 'sonar'`. `references/examples/java-maven-jenkinsfile.md` and `EEA-OVERRIDES.md` now document declaring the plugin explicitly in `pom.xml` so resolution never depends on the executing node.
- A generated Jenkinsfile pre-declared `RELEASE_IMAGE = ''` in the top-level `environment{}` block, then tried to override it with `env.RELEASE_IMAGE = "..."` inside a `script{}` step — a real Jenkins Declarative Pipeline pitfall where the pre-declared value silently wins over the later runtime assignment for every `sh` step. Confirmed via a real Jenkins run: `docker build -t '' .` failing with `invalid tag ""`. `EEA-OVERRIDES.md` now has a dedicated "Never pre-declare a dynamically-computed environment{} variable" section.

### Changed
- De-duplicated the `Dockerfile.test` artifact contract, which was stated near-verbatim in three places (`docker-expert/EEA-OVERRIDES.md`, `jenkins-pipeline/references/dockerfile-test-template.md`, `testing/SKILL.md`): `docker-expert/EEA-OVERRIDES.md` is now the single canonical source; the other two cross-reference it and keep only their own genuinely distinct content (the Jenkins-stage command mapping, respectively the parity principle).
- `code-quality/SKILL.md`'s restatement of the "same Docker image, same command strings" principle now cross-references `testing` instead of repeating it.
- Refocused the `testing` skill's mission: parity-command guidance is trimmed to a short contract (deferring detail to `docker-expert`/`jenkins-pipeline`), and two new sections — "Test quality over test presence" and "Closing a coverage gap" — make real coverage improvement (tests that exercise actual behavior, not ones that just move the number) a first-class, ongoing part of the skill rather than an afterthought. Deleted `testing/references/docker-test-parity.md`, now fully redundant.
- `references/diagnosing-failed-builds.md` now opens with a section on EEA's org-wide GitHub↔Jenkins integration: every repo's commits/PR events/tags auto-trigger the corresponding Jenkins build with no manual step, confirmed live — so a missing build shortly after a push means "not built yet," not "something is broken."
- The "Mandatory pipeline contract"'s Docker Hub release stage now has explicit guidance not to silently invent a release Dockerfile for a repository with no real deployment story (no existing Dockerfile, not a service meant to run anywhere) — ask first, the same way multi-arch and Helm/Fleet release already are.
- The `GitHubEEA` SonarQube PR-decoration binding `curl` call now checks the HTTP response and echoes a visible warning on failure (e.g. a 403 from insufficient token permissions) instead of failing silently with no trace in the build log.
- Consolidated the five separate `2026-07-29` changelog entries below into one.

### Why
Addresses every finding from the `eea/eea.agent.skills#1` PR review (one CI-blocking, several real cross-skill contradictions and metadata inconsistencies), and reframes the `testing` skill around its actual purpose going forward: Jenkins and SonarQube gate on test presence and a coverage percentage, not on whether a test is meaningful, so closing the real coverage gap (currently ~60%, target 80% on at least one active project) needs its own guidance rather than being folded into command-parity mechanics. The additional fixes came from actually re-running the modified skill against a real repo on two fresh branches with two context-isolated agents (one reusing an existing Jenkinsfile as a starting point, one forbidden from looking at any other branch) and watching the real Jenkins builds that followed — both node-dependent Maven plugin resolution and the `environment{}`/`script{}` precedence pitfall are runtime-only failure modes that no amount of local preflight or code review would have caught.

---

## 2026-07-29 — Add Jenkins Pipeline, Code Quality, Quality Fixes, and Testing Skills

### Added
- New `jenkins-pipeline` skill (`src/skills/jenkins-pipeline/`):
  - `SKILL.md` with Jenkins declarative pipeline guidance for EEA projects
  - `EEA-OVERRIDES.md` with the required EEA Jenkinsfile outer structure and stage contract
  - `references/eea-jenkinsfile-template.md` with a full stage-by-stage Jenkinsfile example
  - `references/dockerfile-test-template.md` with the expected `Dockerfile.test` artifact contract
  - `metadata.json` with skill index data
- New `code-quality` skill (`src/skills/code-quality/`):
  - `SKILL.md` with repository-first code quality guidance for AI-generated and legacy code
  - `EEA-OVERRIDES.md` with EEA policy for Jenkins-aligned auto-fix and strict verification
  - `references/jenkins-quality-gates.md` describing the recommended split between auto-fix, lint, typing, and tests
  - `metadata.json` with skill index data
- New `quality-fixes` skill (`src/skills/quality-fixes/`):
  - `SKILL.md` with diagnose → fix → rerun guidance for failing lint, typing, tests, Docker, and Jenkins gates
  - `EEA-OVERRIDES.md` with EEA routing from Jenkins/code-quality preflight failures
  - `references/fix-loop.md` describing the verification-preserving repair loop
  - `metadata.json` with skill index data
- New `testing` skill (`src/skills/testing/`):
  - `SKILL.md` with Docker-based parity guidance between developer test commands and Jenkins stages
  - `EEA-OVERRIDES.md` with EEA policy for developer-reproducible local testing
  - `references/docker-test-parity.md` describing the Docker parity model
  - `metadata.json` with skill index data
- `catalog.yaml` entries for `jenkins-pipeline`, `code-quality`, `quality-fixes`, and `testing`

### Changed
- `src/skills/docker-expert/EEA-OVERRIDES.md`:
  - added `Dockerfile.test` guidance for Jenkins-driven linting, unit tests, coverage export, and integration helpers
  - documents practical `Dockerfile.test` guidance for mixed Python + Node repositories
  - warns against copying `node` / `npm` binaries across images
  - warns to verify the real dependency source when requirements and lockfiles disagree
  - documents `--legacy-peer-deps` as a repository-specific fallback, not a universal default
- `src/skills/jenkins-pipeline/SKILL.md`:
  - requires using the `code-quality` skill mindset when designing pipeline quality stages
  - adds guidance for a dedicated `Auto-fix code style` stage
  - expands stage blueprint to separate auto-fix from strict linting
  - documents workspace propagation for container-based auto-fix steps
  - requires a preflight run of the repository's current quality/test commands before finalizing a Jenkinsfile
  - instructs the agent to surface expected failures and ask whether to repair them first using `quality-fixes`
- `src/skills/jenkins-pipeline/EEA-OVERRIDES.md`:
  - recommends an `Auto-fix code style` stage in EEA Jenkins pipelines
  - adds cross-skill routing to `code-quality` and `quality-fixes`
- `src/skills/jenkins-pipeline/references/eea-jenkinsfile-template.md`:
  - includes an `Auto-fix code style` stage ahead of strict linting
  - includes branch-build auto-commit/push behavior for safe deterministic rewrites

### Why
Provides a reusable set of EEA skills for generating Jenkinsfiles that follow the existing EEA structure, run tests inside Docker, publish JUnit and LCOV artifacts, scan with SonarQube and Trivy, and release images to Docker Hub; for generating and repairing code against those same checks; and for keeping developer-local test commands identical to what Jenkins runs, without relying on Make-only workflows or Jenkins log spelunking.

---

## 2026-05-21 — Integrate skills-ref Validation

### Added
- `scripts/validate-skills.sh` — validates all `src/skills/*` and `skills/*` against the official Agent Skills specification using `agentskills` (from `skills-ref` PyPI package)
- CI workflow step: `pip install skills-ref` + `agentskills validate` for every source and merged skill
- `verify.sh` integration: new `check_skills_agentskills()` reports per-skill spec compliance

### Changed
- `scripts/build.sh`: moved auto-generated HTML comments (`<!-- Merged Build ... -->`) to **after** the YAML frontmatter block so merged `skills/*/SKILL.md` files start with `---` and pass spec validation
- Rebuilt all 7 skills with corrected comment ordering
- `README.md`: added `eea-design-system` to skills table, documented `validate-skills.sh`, updated CI description
- `docs/BOOTSTRAP.md`: added `agentskills validate` / `skills-ref` validation section

### Why
The Agent Skills specification requires `---` as the first line of `SKILL.md`. Our merged output previously failed `agentskills validate` due to comment lines preceding frontmatter. This ensures all distributed skills are spec-compliant.

---

## 2026-05-21 — Add EEA Design System Skill

### Added
- New `eea-design-system` skill (`src/skills/eea-design-system/`):
  - `SKILL.md` with agentskills.io-compliant YAML frontmatter
  - `references/DESIGN.md` — canonical design tokens (colors, typography, spacing, components)
  - `EEA-OVERRIDES.md` — EEA logo legal rules, WIPO restrictions, corporate identity manual links
  - `metadata.json` with skill index data
  - `assets/` — 12 official logos (EEA + BISE, FISE, WISE Freshwater, WISE Marine, color + white variants)

### Changed
- `scripts/build.sh`: copy `DESIGN.md` and `assets/` to `skills/` output during build
- Normalize YAML frontmatter across all 7 skills:
  - `name` now matches directory name (fixed 4 skills with `vercel-` prefix)
  - Moved non-spec top-level keys (`category`, `risk`, `upstream`, etc.) into `metadata` block
- Updated 4 existing skills to remove "(future)" label from `eea-design-system` handoff references

### Why
Makes the EEA Design System discoverable and loadable as a reusable agent skill. Keeps DESIGN.md as a peer reference document per agentskills.io spec, rather than inlining tokens into SKILL.md.

---

## 2026-05-17 — Move Agent Profiles to docs/agent-profiles/

### Changed
- Move per-tool agent wiring docs from `agents/` to `docs/agent-profiles/`:
  - `agents/opencode.md` → `docs/agent-profiles/opencode.md`
  - `agents/claudecode.md` → `docs/agent-profiles/claudecode.md`
  - `agents/hermes.md` → `docs/agent-profiles/hermes.md`
  - `agents/gemini.md` → `docs/agent-profiles/gemini.md`
  - `agents/pi.md` → `docs/agent-profiles/pi.md`
  - `agents/README.md` → `docs/agent-profiles/README.md`
- Create new `agents/README.md` explaining the directory is reserved for agentget-compatible sub-agent prompts (`*.agent.md`)
- Update all cross-references in `README.md`, `AGENTS.md`, `docs/BOOTSTRAP.md`, `CONTRIBUTING.md`, `scripts/install.sh`, and `docs/decisions/installer-backup-merge.md`

### Why
The `agents/` directory name is semantically reserved in the [agentget](https://github.com/joeyism/agentget) framework for sub-agent system prompts (`*.agent.md`), not for tool wiring instructions. This change keeps the repository aligned with agentget conventions while preserving all documentation.

---

## 2026-05-16 — Safe Installer: Backup and Merge Existing Configs

### Changed
- `scripts/install.sh`:
  - Back up existing agent configs before modifying (`--no-backup` to skip)
  - Detect and merge into existing `opencode.json` and `opencode.jsonc` instead of overwriting
  - Use robust Python-based JSONC parser (handles comments and trailing commas without destroying `//` in URLs)
  - For Claude/Hermes/Pi/Gemini: append EEA harness reference to end of existing file instead of replacing
  - Detect if symlink already points to EEA harness and skip gracefully
  - Back up existing skills before `--force` overwrite

### Documentation
- `docs/BOOTSTRAP.md`: Add "Already Have a Global Config?" section covering backup behavior, restore commands, and why merge vs. overwrite
- `agents/opencode.md`: Add "Option E: Merge with an Existing Global Config" with before/after JSON examples and restore instructions
- `agents/claudecode.md`: Add "Option A½: Preserve an Existing CLAUDE.md" with manual steps and restore instructions

### Why
Prevents accidental loss of personal agent instructions (e.g., graphify config, team rules) when installing the EEA harness.

---

## 2026-05-16 — Harness Slimming and Rule Extraction

### Changed
- Slim down `harness/EEA-HARNESS.md`:
  - Use explicit file paths for rule references (`rules/eeaprohibitions.rules.md`, `rules/eeamandatory.rules.md`)
  - Remove verbose CHANGELOG Best Practice section from harness (keep it slim)
- Extract detailed CHANGELOG guidance into standalone `rules/changelog.process.md`
  - Remove repo-specific CI enforcement reference (not org-wide applicable)
  - Remove CalVer format mandate — agents must follow each project's existing convention
- Update `rules/eeamandatory.rules.md`:
  - MAND-09 cross-reference now points to `rules/changelog.process.md`
  - Add MAND-10: review `README.md` and other key docs before committing

### Documentation
- Update `README.md` repo structure diagram to include `changelog.process.md`
- Update `rules/README.md` to list `changelog.process.md` in Available Rule Sets

---

## 2026-05-16 — Installer Consolidation

### Changed
- Consolidate 8 installation methods into 3 canonical methods:
  - **A. Automated Global Install** — `agentget install` or `curl | bash`
  - **B. Manual Global Install** — clone + symlink per agent
  - **C. Project-Embedded** — remote URL, git submodule, or inline `AGENTS.md`
- Fix 7 mismatches between `plugins/agentget.json` and `scripts/install.sh`:
  - Add Pi harness symlink (`~/.pi/agent/AGENTS.md`)
  - Add Gemini harness symlink (`~/.gemini/GEMINI.md`)
  - Add `~/.agents/skills/` to `install_skills()`
  - Standardize agent profile name: `claudecode` → `claude`
  - Add `rules.installPaths` to `agentget.json`
  - `install_opencode()` now copies canonical template file (was hardcoded JSON)
  - Make skills/rules installation unconditional (not gated by agent detection)
- Discontinue GitHub Releases distribution. Skills are now always installed from source via the install script or agentget.

### Documentation
- Rewrite `docs/BOOTSTRAP.md` with 3-method structure and per-agent wiring
- Update `README.md` Quick Start and Distribution Options
- Add cross-reference notes to all `agents/*.md` profiles
- Add `.planning/codebase/INSTALL-CONFIG-CONCERNS-2026-05.md` detailed analysis
- Add installer alignment section to `.planning/codebase/CONCERNS.md`

---

## 2026-05-04 — v1.3.0 (Last Semver Release)

### Changed
- *(Content from original v1.3.0 release notes)*

---

## 2026-04-30 — Restructure for agentget

### Changed
- Restructure repository for [agentget](https://github.com/joeyism/agentget) compatibility
- Move source skills from `skills/` to `src/skills/`
- Move merged distributable skills from `dist/skills/` to `skills/`
- Remove `dist/` directory entirely
- Update all CI workflows, build scripts, and documentation to reflect new paths
- Add scaffolding directories for agentget content types: `agents/`, `instructions/`, `rules/`, `plugins/`

### Documentation
- Update `README.md`, `CONTRIBUTING.md`, and `docs/SYNC-STRATEGY.md` with new paths
- ~~Add `docs/RESTRUCTURE-PLAN.md` tracking the restructure~~ (removed 2026-05-17)
- Add README files to all new and renamed directories

---

## 2026-04-21 — Commit dist/ directory

### Changed
- Commit `dist/` directory to repository for immediate user access
- Simplify installation instructions — clone and copy, no build required
- Add CI safeguard `build-sync` to ensure `dist/` stays in sync with source

### Documentation
- Update `README.md` with simplified clone-and-copy instructions
- Update `docs/SYNC-STRATEGY.md` with committed `dist/` approach
- Update `CONTRIBUTING.md` with rebuild-and-commit workflow

---

## 2026-04-21 — Initial Setup

### Added
- Initial repository setup with full structure
- `docker-expert` skill with two-file overlay pattern
- `catalog.yaml` machine-readable skill index
- `shared/` directory with EEA design foundations and style guide
- `workflows/` directory with multi-skill orchestration recipes
- `.github/workflows/validate-skills.yml` CI validation
- `CONTRIBUTING.md` with sync and override conventions
- `README.md` with overview and quick start

### Documentation
- `EEA-style-guide.md` placeholder
- `design-foundations.md` placeholder
- `data-schemas.md` placeholder
- `data-report.md` workflow placeholder
