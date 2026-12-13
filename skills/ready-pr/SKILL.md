---
name: ready-pr
description: "Take a task end to end, unattended, to a pull request that is ready for the user to merge: finish the change, prove it, review it, file it, babysit it, and stop at the merge gate without merging. Use only when the user says 'ready-pr' or 'ready pr'."
license: MIT
---

# Ready PR

The user triggered this because they are not watching. They want the task
done end to end and handed back as a pull request they only need to merge.
Your updates go unread until long after you stop. You own the work from its
current state to a ready PR.

Use this skill only when the user explicitly said "ready-pr" or "ready pr".
Never infer it from phrases like "ship it", "finish this", or "full stop".

<!-- Adapted from the `full-send` and `full-stop` skills in https://github.com/t3dotgg/tstack (MIT, Theo Browne). -->

## What the trigger authorizes

Saying "ready-pr" is the user's explicit confirmation for these actions on
this task's own branch, without asking again for each one:

- Create a branch for the task if you are on a shared branch.
- Commit, and push the task's branch.
- Rebase it onto the latest target branch, and push the rebase with
  `--force-with-lease` against the head you observed before rebasing.
- Open the pull request, fix review findings and CI failures, and reply to
  review comments.

It never authorizes:

- Merging, enabling auto-merge, entering a merge queue, or asking anything or
  anyone else to merge.
- Pushing to the default branch, an integration branch (`main`, `master`,
  `develop`), a release branch, or any branch this task did not create or
  was not explicitly given.
- Force-pushing any other branch, closing pull requests or issues, deleting
  data, touching production, or changing things outside the repository.
- Bypassing branch protection, required checks, or security scans.
- Skipping a project's rules about how or when to test (see "Testing").

Before each commit, scan the staged diff for secrets and private details. Stop
and ask if you find any.

## Steps

1. **Finish the change.** Complete the goal with the smallest change that
   works. Fix the case that happened, not every case that could.
2. **Prove it.** Get proof for every change you made. See "Proof".
3. **Review it.** Use the `review-loop` skill. If no reviewer from another
   provider is reachable, run the same-provider fallback, label it, and report
   it; do not stop the run for this alone.
4. **File the PR** with the `file-pr` skill. Rebase onto the latest target
   branch first. Include the Verification section.
5. **Babysit the PR** with the `babysit-pr` skill. Fix real findings and CI
   failures. Get proof for each fix before you push it.
6. **Stop at the merge gate.** See "Handoff".

Stay active from step 1 to step 6. If you end your turn while checks or bots
are pending, the work stops, because nobody will prompt you again. Wait with
the watcher from `babysit-pr`, so something wakes you when the PR changes. In
T3 Code, call `unwatch_pull_request` before you hand off or ask a question.

If the PR has auto-merge enabled or sits in a merge queue, disable it or
remove it before you push, and report that you did. If you cannot prevent an
automatic merge, stop and ask before pushing.

## Testing

Follow the project's testing rules, including any rule to ask before a test
method (running the app, a dev server, browser automation, computer use,
simulators, devices). The trigger does not lift those rules.

A project can opt in to let `ready-pr` use such methods without asking, by
naming them in its agent instructions, for example in `AGENTS.md`:

```markdown
## ready-pr

ready-pr may use without asking: running the app, dev server, browser automation, screenshots
```

Use only the methods listed there. If proof needs a method that is neither
allowed by default nor listed, ask the user (see "Asking the user").

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks the repository's CI runs (typecheck, lint, tests), with the
  same commands CI uses.
- Keep a permanent test when the repository's testing bar requires one.
  Otherwise a temporary test that fails before the fix and passes after is
  valid proof; delete it before committing and record it in the PR's
  Verification section.
- For UI and runtime behavior, run the app and look at the change, when the
  project allows that method (see "Testing"). Green mocked tests do not prove
  that the user experience works.

When you cannot prove a change, you do not have full confidence. Ask the user.

## Merge gate

The PR is ready when all of these are true on the latest commit:

- Your proof covers every change in the diff.
- Required checks are green, and so are the repository's quality gates even
  when branch protection does not list them.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the target branch, and the host reports it as
  mergeable.

## Handoff

Fetch the target branch and check the live PR: head, base, checks, reviews,
and mergeability. Confirm it is open, not a draft, and not set to merge
without the user. If someone else merged it, report that instead.

- **Ready to merge:** the merge gate passes. Leave the PR open and unmerged.
- **Waiting for required approval:** only human approval remains. Confirm that
  this is the actual blocker.
- **Blocked:** explain what prevents readiness, what you tried, and what is
  needed.

Report: the PR link, final head, verdict (ready, waiting, or blocked), proof,
review-loop outcome, remaining risks, and each decision you made for the user.
State that the PR is still open and unmerged.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
something, use the harness's question tool so the thread shows that it is
waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex, or
the question tool your harness has. Put all the context in the question: the
PR link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change, or proof needs a test method the project has
  not allowed.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside what the trigger authorizes.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those
decisions in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.

---

<!-- BEGIN EEA-OVERRIDES -->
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

<!-- END EEA-OVERRIDES -->

<!-- Merged Build: upstream SKILL.md + EEA-OVERRIDES.md -->
<!-- Auto-generated by scripts/build.sh - DO NOT EDIT DIRECTLY -->
<!-- Source: https://github.com/eea/eea.agent.skills -->
