# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-08 -->

## EEA-Specific Patterns

### Single-skill distribution

Upstream's `grill-me` now dispatches to a separate `grilling` skill. This
repository publishes `grill-me` as one skill, so use the procedure below
directly when the host cannot call a separate Skill tool.

Interview the user until you reach shared understanding. Model the plan as a
design tree: each decision branches into decisions that depend on it.

Work in rounds. The frontier is every decision whose prerequisites are settled.
Ask all questions on the current frontier in one round, number them, and give a
recommended answer for each. Word each question so “yes” accepts the
recommendation. Wait for the user's answers before the next round, then recompute
the frontier. Keep dependent questions for later rounds.

When a question depends on a fact you can inspect, use the repository and
available tools to find that fact instead of asking the user. Ask the user only
for decisions they own. Do not act on the plan until the user confirms that you
have reached shared understanding.

## Notes

- Upstream source: https://github.com/mattpocock/skills
- License: MIT
- The upstream `grill-me` skill forwards to `grilling`; this package includes
  that procedure inline for hosts without a separate Skill tool.
