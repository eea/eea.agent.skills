# EEA AI Harness

> **The canonical organization-wide AI harness for all EEA coding agents.**

This repository is the single source of truth for how AI coding agents (OpenCode, Claude Code, Gemini, Copilot, Codex, etc.) behave across all European Environment Agency (EEA) projects.

It contains org-wide rules, reusable skills, mandatory protocols, shared knowledge, and tool-specific wiring instructions.

> The Initial Owner of the Original Code is [European Environment Agency (EEA)](https://www.eea.europa.eu/).

---

## Quick Start

### For Developers

Add the EEA harness to your project in 30 seconds. Pick **one** of the three methods:

**A. Automated Global Install (recommended)** — one command for all your agents:
```bash
# With agentget
agentget install eea/eea.agent.skills

# Or with curl
curl -fsSL https://raw.githubusercontent.com/eea/eea.agent.skills/main/scripts/install.sh | bash
```

**B. Manual Global Install** — clone once, symlink per agent:
```bash
git clone https://github.com/eea/eea.agent.skills.git ~/.eea/agent-harness
~/.eea/agent-harness/scripts/install.sh --local
```

**C. Project-Embedded** — no global setup, reference inside one project:
```bash
# OpenCode: remote URL in your project's opencode.json
cat > opencode.json << 'EOF'
{
  "instructions": [
    "https://raw.githubusercontent.com/eea/eea.agent.skills/main/harness/EEA-HARNESS.md"
  ]
}
EOF
```

Full bootstrap guide: [`docs/BOOTSTRAP.md`](docs/BOOTSTRAP.md)

After installing, run the health check to verify everything is wired correctly:

```bash
./scripts/verify.sh
```

For **Codex**, install from a local clone with `./scripts/install.sh --local --agent codex`, then check it with `./scripts/verify.sh --agent codex --harness-dir "$(pwd)"`. This connects the EEA harness through Codex's global `AGENTS.md` (or an existing `AGENTS.override.md`) and installs skills in `~/.agents/skills`. See the [Codex profile](docs/agent-profiles/codex.md). The `agentget` manifest lists the shared skill directory, but Codex instruction wiring is performed by `install.sh`.

After a `git pull`, refresh Codex's copied skills with `./scripts/install.sh --local --agent codex --update`.

### For Project Maintainers

Create project-local instructions that add to the org harness:

```bash
mkdir -p .agents
cp ~/.eea/agent-harness/templates/dot-agents/AGENTS.md .agents/AGENTS.md
# Edit .agents/AGENTS.md with project-specific rules
cp ~/.eea/agent-harness/templates/dot-agents/opencode.json opencode.json
```

For Codex, put project instructions in the repository root `AGENTS.md`; Codex does not discover `.agents/AGENTS.md`. See the [Codex profile](docs/agent-profiles/codex.md).

---

## Repository Structure

```
ea.agent.skills/
├── harness/
│   └── EEA-HARNESS.md           # ORG-WIDE: canonical harness for all EEA projects
├── AGENTS.md                    # REPO-LOCAL: how to work on THIS repo
├── skills/                      # Distributable merged skills (do not edit directly)
├── src/skills/                  # Source: upstream SKILL.md + EEA-OVERRIDES.md
├── rules/                       # Org-wide prohibitions & mandatory behaviors
├── shared/                      # Cross-project knowledge base
├── instructions/                # Generic org-wide instruction templates
├── workflows/                   # Multi-skill orchestration recipes
├── plugins/                     # Tool-specific adapters (agentget manifest)
├── scripts/                     # Build + install automation
│   ├── build.sh
│   ├── install.sh
│   ├── verify.sh
│   └── validate-skills.sh
├── docs/                        # Documentation and per-tool agent profiles
├── templates/                   # Templates for project-local .agents/ setup
├── catalog.yaml                 # Machine-readable skill index
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

### Key Design Decision: Two-Layer Harness

| Layer | File | Purpose |
|-------|------|---------|
| **Org-wide** | `harness/EEA-HARNESS.md` | Loaded by ALL EEA projects. Contains routing, prohibitions, mandatory actions, skill references. |
| **Repo-local** | `AGENTS.md` (root) | Only for this repo. Describes how to maintain the harness itself. |
| **Project-local** | `{repo}/AGENTS.md` | Per-project rules that add to org harness. |

This separation ensures:
- **Org rules** are version-controlled and distributed automatically
- **Repo rules** don't leak into other projects
- **Project rules** can add context without duplicating org standards

---

## The Harness

### What It Contains

The canonical org harness ([`harness/EEA-HARNESS.md`](harness/EEA-HARNESS.md)) includes:

1. **Context Routing Rules** — when to load which skills
2. **Global Prohibitions** — security, operational safety, code quality rules that apply everywhere
3. **Mandatory Actions** — required behaviors (show git status, propose commit message, ask for confirmation)
4. **Knowledge Accumulation Protocol** — how to capture decisions and gotchas
5. **Skill Library Reference** — catalog of available skills with usage instructions
6. **Tool-Specific Wiring** — how to connect OpenCode, Claude, Gemini, etc.

### Distribution Options

| Method | Best For | Command | Agents Supported |
|--------|----------|---------|------------------|
| **A. Automated Global Install** | Most users — one command, all agents | `agentget install eea/eea.agent.skills` or `curl \| bash` | OpenCode, Claude, Hermes, Pi, Gemini; Codex via `install.sh` |
| **B. Manual Global Install** | Air-gapped or control-oriented users | `git clone ... && ./scripts/install.sh --local` | OpenCode, Claude, Hermes, Pi, Gemini, Codex |
| **C. Project-Embedded** | No global setup, harness lives in one project | Remote URL, git submodule, or inline copy in project | Any agent |

---

## Skills

### Available Skills

| Skill | Description | Category | Upstream Source |
|-------|-------------|----------|-----------------|
| `docker-expert` | Advanced Docker containerization, multi-stage builds, security hardening | devops | [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) |
| `react-best-practices` | React/Next.js performance optimization (70+ rules) | frontend | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `composition-patterns` | React composition patterns, compound components | frontend | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `web-design-guidelines` | UI review, accessibility, UX audit | design | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `react-native-skills` | React Native/Expo best practices | mobile | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `react-view-transitions` | View transitions, animations, shared elements | frontend | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `eea-design-system` | EEA design system for Volto-based web applications | design | Self-contained (EEA-specific) |
| `jenkins-pipeline` | EEA Jenkins declarative pipelines with Docker tests, SonarQube, Trivy, and releases | devops | Self-contained (EEA-specific) |
| `code-quality` | Produce and repair code so it passes repository and Jenkins quality gates | software-development | Self-contained (EEA-specific) |
| `quality-fixes` | Diagnose and repair failing lint, typing, test, Docker, and Jenkins gates | software-development | Self-contained (EEA-specific) |
| `testing` | Developer/Jenkins test-command parity and meaningful test coverage | software-development | Self-contained (EEA-specific) |
| `plone-frontend-developer` | Plone/Volto frontend engineering for any EEA project or add-on | frontend | Self-contained (EEA-specific) |
| `plone-backend-developer` | Plone 6 backend development for any EEA project | backend | Self-contained (EEA-specific) |
| `volto-cypress-writer` | Cypress E2E for Plone/Volto add-ons and projects | frontend | Self-contained (EEA-specific) |
| `caveman` | Answer-first terse style with ultra-compressed and Classical Chinese modes | productivity | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| `grill-me` | Relentlessly interview a plan or design until every branch is resolved | productivity | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `handoff` | Compact a conversation into a handoff document for the next agent | productivity | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `security-audit` | Multi-phase security audit with independently verified, machine-readable findings | security | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) |
| `unslop` | Cut AI tells from writing, stable rule-id catalog | writing | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `technical-writing` | Layered doc standard: Diátaxis, Google style, STE, Global English | writing | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `benchmark-checklist` | Vet perf numbers with run evidence before reporting or acting | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `tdd` | Failing-test-first bug-fix cadence with impractical-test guardrails | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `blast-radius` | Find what a change breaks; prove the key safety fact by running code | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `correct` | Kill repeat agent mistakes at the highest level that works | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `engineering-principles` | 24 engineering principles; inline index + one rule per leaf file | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `show-me-your-work` | TSV decision trail for long or unattended work, cross-model audit | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `create-verification-skill` | Generate project-local verify skills with a seeded feature map | software-development | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack) |
| `leaving-pr-comments` | Attribution note, secrets check, and direct style for agent-posted GitHub comments | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `file-pr` | Concise problem-first PR with a Verification section | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `babysit-pr` | Watch a PR through CI and review bots, fix real findings; ships `pr-wait` | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `modernize` | Rebase an old PR and decide MODERNIZE, REWORK, or CLOSE | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `takeover` | Finish someone else's PR, branch, or thread and keep their credit | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `council` | Parallel review by models from different providers until they agree | software-development | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) |
| `review-loop` | One other-provider reviewer in a budgeted loop until both agents agree | software-development | Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) `sol-loop` |
| `ready-pr` | Take a task through proof, review, and CI to a PR ready for the user to merge | software-development | Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) `full-send` and `full-stop` |

### Installing Skills

**Option 1: Copy from cloned repo**
```bash
git clone https://github.com/eea/eea.agent.skills.git
cp eea.agent.skills/skills/docker-expert/SKILL.md ~/.config/opencode/skills/docker-expert/SKILL.md
```

**Option 2: agentget**
```bash
agentget install eea/eea.agent.skills
```

> **Note on GitHub Releases:** GitHub Releases distribution is **discontinued** as of 2026-05-16. Skills are now always installed from source via the install script or agentget. Previous releases and tags have been removed. See [CHANGELOG.md](CHANGELOG.md) for details.

### Using Skills

Invoke naturally in any agent:
```
Use docker-expert to containerize this Python app
Use react-best-practices to optimize this component
Use web-design-guidelines to audit accessibility
```

---

## Sync Strategy: Two-File Overlay

Each skill follows a two-file overlay pattern:

1. **`src/skills/<name>/SKILL.md`** — Upstream base content (auto-updated from upstream source)
2. **`src/skills/<name>/EEA-OVERRIDES.md`** — EEA-specific customizations

```
┌─────────────────────────────────────────┐
│              Agent loads                 │
│         SKILL.md + EEA-OVERRIDES.md     │
└─────────────────────────────────────────┘
         ↓                    ↓
┌─────────────────┐  ┌─────────────────────┐
│   Upstream      │  │   EEA Overrides    │
│   (src/skills/) │  │   (src/skills/)    │
└─────────────────┘  └─────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│   Merged output → skills/<name>/        │
│   (agentget discovers from here)        │
└─────────────────────────────────────────┘
```

**Benefits:**
- Upstream changes apply automatically (no merge conflicts in override sections)
- EEA customizations never lost during upstream updates
- Clear separation of "what's upstream" vs "what's EEA"

📄 **Full sync strategy:** [docs/SYNC-STRATEGY.md](docs/SYNC-STRATEGY.md)

---

## Adding Skills to the Harness

### Adding a New Skill

1. **Create skill directory** under `src/skills/{skill-name}/`
2. **Add upstream `SKILL.md`** (if based on upstream source)
3. **Create `EEA-OVERRIDES.md`** with EEA-specific customizations
4. **Add `metadata.json`** with skill metadata
5. **Update `catalog.yaml`** with new skill entry
6. **Build merged skill**: `./scripts/build.sh {skill-name}`
7. **Verify**: check that `skills/{skill-name}/SKILL.md` was generated correctly and `git status` shows the expected changes
8. **Commit**: `skill: add {skill-name}`

### Updating an Existing Skill

1. **Sync upstream** changes to `src/skills/{name}/SKILL.md`
2. **Update `EEA-OVERRIDES.md`** if upstream changes affect EEA customizations
3. **Rebuild**: `./scripts/build.sh {name}`
4. **Update `catalog.yaml`** version if applicable
5. **Commit**: `skill: update {name} to v{X.Y.Z}`

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Adding new skills
- Updating existing skills
- Updating the org harness (`harness/EEA-HARNESS.md`)
- Adding new agent profiles
- Sync workflow documentation

### Maintaining the Harness

When an agent makes a mistake the harness should have prevented, add a rule instead of rewriting the prompt.

See [`docs/harness-maintenance.md`](docs/harness-maintenance.md) for the full maintenance philosophy and process.

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use For |
|------|---------|
| `skill:` | Adding or updating a skill |
| `harness:` | Changes to `harness/EEA-HARNESS.md` or org-wide rules |
| `docs:` | Documentation updates |
| `build:` | Build script or CI changes |
| `chore:` | Maintenance, dependencies, formatting |

---

## CI/CD

### Validation Workflow

`.github/workflows/validate-skills.yml` runs on every push:
- Lint `SKILL.md` files for structural conformance
- Check token count (warn if > 500 lines / 5k tokens)
- Validate `catalog.yaml` schema
- Verify `skills/` is up-to-date with `src/skills/`
- Run `agentskills validate` (via `skills-ref`) against all source and merged skills for Agent Skills spec compliance

### Harness Validation

`.github/workflows/validate-harness.yml` runs when harness files change:
- Verify `harness/EEA-HARNESS.md` exists and is valid
- Check all referenced files exist
- Scan for accidental secrets
- Validate agent profiles

### CHANGELOG Check

`.github/workflows/check-changelog.yml` runs on pull requests to ensure:
- Significant changes are documented in `CHANGELOG.md`
- Entries follow the established format

---

## License

MIT — See [LICENSE](LICENSE)
