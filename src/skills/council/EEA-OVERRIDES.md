# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-10 -->

## Choosing council members

- Sending EEA code to external model providers for review is allowed: most EEA source code is open source or non-sensitive. Do not send secrets, credentials, personal data, or files the repository marks as confidential. If the task involves such material, ask the user first.
- Council members depend on what the developer has available: their own provider subscriptions, or models reachable through the EEA AI Gateway. Members named in the user's instructions (`AGENTS.md`, `CLAUDE.md`, or the request) win.
- Prefer three providers. If only two are reachable, run a two-member council and say so in the report and the PR table. With fewer than two providers, report that the council could not run. Same-provider reviewers do not count as separate members.
- Never silently substitute a model. Report which members ran, through which route (subscription or gateway), and at which reasoning effort if exposed.

## Harness mapping

- In OpenCode, start one subagent per member with the `subagent` tool, each configured for its model (for example an agent profile per provider, or the gateway's model IDs).
- In Codex, use the available delegation tool only when delegation is enabled and allowed by applicable instructions.
- In Claude Code without T3 Code, a member from another provider needs a subagent or tool set up to call that model, such as one routed through the EEA AI Gateway. If none exists, report it rather than running Claude-only members.

## Scores and scope

- Tell code-review members that EEA repositories gate on Jenkins tests and SonarQube coverage. A missing regression test for a behavior change under a coverage gate is a real finding, not a nit.
