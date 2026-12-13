---
name: review-loop
description: "Have one strong reviewer model from a different provider review a change in a short, budgeted loop until both agents agree, with severity grading and a findings ledger that keeps the diff small. Use when the user says 'review loop' or asks for a second-model review before filing or updating a PR."
license: MIT
---

# Review Loop

Make a change more correct before (or sometimes after) filing a pull request:
one reviewer model from a different provider reviews it in a loop until you
both agree.

Make the smallest changes that settle real findings. Watch for scope creep
and push back when a finding is not worth its cost.

<!-- Adapted from the `sol-loop` skill in https://github.com/t3dotgg/tstack (MIT, Theo Browne), made provider-neutral. -->

## Budget

- Default: 3 rounds total. Round 1 is full. Later rounds check only changed
  code and open findings.
- Extend to 5 only for security, permissions, auth, data loss, or
  state/concurrency, while a blocker or should stays open with evidence. Or
  when the user asks.
- Stop early if a round returns only nits. Declined nits, comment/doc/format-only
  fixes, and deleting or trimming low-value tests need no new round.
- One reviewer only. The reviewer must not start subagents or other reviewers.
- Keep a ledger: id, severity, outcome, and token usage if the harness returns
  it. Never guess usage.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid`. Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<target-branch>`, where the target is the
  branch the PR will go to. No remote: a base the user names, or `HEAD` for
  uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
Use one diff command all rounds. State intent and out-of-scope in 1-2
sentences. Run the checks that cover the change. Do not send code this change
breaks. Note missing or failing checks in the brief.

## 2. Pick the reviewer

1. A reviewer the user named in the request.
2. A default reviewer named in the project's or user's agent instructions
   (`AGENTS.md`, `CLAUDE.md`, or equivalent).
3. Otherwise, the latest flagship model, at high reasoning effort, from a
   provider other than the one you run on, among the models this developer
   can reach.

Resolve the model from the harness's model list. Do not hardcode a model ID.
Record provider, model, and effort only if the harness exposes them.

If no model from another provider is reachable, say so. A same-provider review
is a fallback, not a substitute: run one only if the user agrees, and label it
"same-provider review" everywhere you report it. Never silently substitute a
model.

## 3. Start the reviewer

Use the harness's delegation tool, one review task per round:

- T3 Code: `orchestrator_capabilities` to resolve the model, then
  `delegate_task` with `role: "review"`, `mode: "async"`, and a new
  `clientRequestId` per round. Save the `taskId`. Do not review through
  `t3_thread_send`, `create_threads`, or `t3_thread_launch`.
- OpenCode: the `subagent` tool, with an agent configured for the reviewer's
  model.
- Codex: the available delegation tool, only when delegation is enabled and
  allowed by applicable instructions.
- Claude Code: a subagent or tool set up to call the reviewer's model. A
  default subagent runs on the same provider, so it does not count.

Do not edit scoped files while a review runs. Wait for the result. Do not poll
or start a second reviewer. Timeout, error, or no reply is not approval. On
failure, cancel, confirm the task stopped, and restart with the ledger.

Round 1 brief (delegated reviewers get no conversation history):

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
guards, or low-value/redundant tests the intent does not need (name the fix:
delete, trim, or fold). Ask for a test only when you name the realistic future
regression and why existing checks and the repo's test gate miss it. Other
paths, rare cases, small perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 4. Answer findings

Check each finding and its severity yourself. Another path, rare case, small
cost, or a bare "add a test" ask that the repo's testing bar does not require
is a nit, whatever label it came with.

- Agree: smallest fix. Prefer delete or narrow over a new lock, cache,
  helper, or option. Fix the case that happened and prove the fix (repro,
  throwaway test, or runtime check). Keep a permanent test when the repo's
  testing bar requires it; delete throwaway repro tests after verifying.
  Never add tests only to satisfy a nit.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List it as a follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If review
grew the diff, cut first. Do not agree just to end the loop.

## 5. Next round

Start one only if budget remains and a blocker or should is open, behavior
code changed, or the last approval does not cover the current behavior diff.
Start a fresh review task, or follow up the saved one if the harness supports
it. Send the round 1 brief, the ledger (`fixed:` / `disagree:` / `declined:`
plus evidence), the same base diff, and the change since last round. Tell the
reviewer: open ids and changed code only. Mark each old id `resolved` or
`still open: <reason>`.

## 6. Stop and report

- **Agreed:** APPROVE on the current behavior diff, no blocker or should open,
  no concern of your own.
- **Stuck:** an item stays disputed after two replies, or the budget ends.
  Show both sides in 2-3 lines each. The user decides. Budget end is not
  approval.

Do not push during the loop. Push after agreement only if the user asked to
push, ship, or update the PR. If you push to a PR, add this line to the PR
description, above the model and harness line:

`Reviewed with review-loop: <N> rounds with <model>. Verdict: approved`

Add `on <effort>` only if verified.

Report: rounds, reviewer model and route, what the reviewer changed, diff size
before and after, fixed and declined findings with reasons, usage if exposed
(otherwise say it was not), and whether you pushed.

---

<!-- BEGIN EEA-OVERRIDES -->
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

<!-- END EEA-OVERRIDES -->

<!-- Merged Build: upstream SKILL.md + EEA-OVERRIDES.md -->
<!-- Auto-generated by scripts/build.sh - DO NOT EDIT DIRECTLY -->
<!-- Source: https://github.com/eea/eea.agent.skills -->
