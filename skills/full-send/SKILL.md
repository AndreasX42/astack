---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

If the user triggered this, it's because they are not watching this thread, and
they want you to complete the work end-to-end autonomously. Your updates and
your final message go unread until long after you stop. You own the work from
its current state to a merged PR.

If the user did not explicitly request "full send" in some clear way, do not
assume full autonomy. If they did, everything below applies.

The user grants you permission to:

- Merge the PR once the merge gate passes.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Use the test methods that Proof needs, without asking first.

## Testing permission

A "full send" request is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the
user, this request replaces that rule for this task.

That includes ask-first rules for computer use, browser automation,
simulators and devices, running the app or a dev server, screenshots, and
visual checks. Use the method that gives direct proof. List it in the
report.

Rules about how to test still apply. Follow rules that name the correct
command, fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. It does not override a repo's keep bar for
permanent CI tests. If a preferred method cannot prove the change, use a
gated method under this permission.

It covers only the tests needed for this task. It does not add permission
for the steps under "Asking the user", such as production changes or data
deletion. It also does not bypass a harness or system approval prompt if
one appears.

## Models

Read `models.yaml` from the parent of the `skills` directory that contains
this skill. Do not read a `models.yaml` in the target repo. The implementer
uses the `full-send.implementer` slot. The reviewer uses `full-send.reviewer`.
Pass `provider`, `model`, `fast`, `thinking`, and `context` through to the
harness. In T3 Code, resolve the slot with `orchestrator_capabilities`, then
`delegate_task`. Elsewhere, use the harness subagent tool. In Cursor, `Task`
with `generalPurpose` and the listed model that matches the slot. If the user
names a model, that name wins for that spawn. If the file, a slot, or a field
is missing, or the harness cannot run that model, say so and do that part
yourself. Do not pick a different model.

## Steps

You orchestrate. You do not implement the change. The implementer and the
reviewer never run at the same time, and you do not edit the checkout while
either of them runs.

1. **Implement.** If you are on the default branch, create a branch first.
   Spawn one writable subagent on `full-send.implementer`. Give it the user's
   request, the task branch, and the scope rule: the smallest change that
   works, the case that happened, not every case that could. This skill's
   testing permission applies to it. It proves each change and returns the
   command output, not a summary. It commits on the task branch. Commit
   subjects and bodies go through the `unslop` skill. It does not file the
   PR, babysit, merge, or push the default branch. Resume the same agent for
   later fixes.
2. **Prove it.** Proof is the command output the implementer returned. See
   "Proof". If that output is missing, re-run the proof yourself before you
   file.
3. **Review it.** After the implementer returns, spawn one read-only subagent
   on `full-send.reviewer` and tell it to follow the `code-review` skill. Pass
   the user's request as the spec and the fixed point: the merge-base with the
   default branch, including uncommitted work when that work is part of the
   change. Tell it to run both axis agents on this same slot. Check every
   finding against the code. Send only real bugs in the intended case back to
   the implementer, and have it prove each fix. Prefer deleting or narrowing
   code. Do not grow the diff to chase nits. A reviewer you cannot spawn does
   not block the PR. Run `council` only when the user asked for council.
4. **File the PR** with the `file-pr` skill. Rebase onto the latest default
   branch first. Conflict fixes go back to the implementer. Include a brief
   Verification note showing how you proved the change (`Tests kept: none` is
   fine when no permanent test cleared the bar).
5. **Babysit the PR** with the `babysit-pr` skill. Send real findings and CI
   failures back to the implementer. You push the task branch. Get proof for
   each fix before you push it.
6. **Merge** when the merge gate passes.
7. **Report** in your final message: the PR link, the merge commit, your proof,
   the spec and standards outcome (what you fixed and what you declined),
   and each decision you made for the user. Run that report through the
   `unslop` skill.

Stay active from step 1 to step 7. If you end your turn while checks or bots are
pending, the work stops, because nobody will prompt you again. Wait with the
watcher from `babysit-pr`, so something wakes you when the PR changes. In T3
Code that is `watch_pull_request`. If you stop before the merge, call
`unwatch_pull_request` first.

## Proof

Proof is command output, a reproduction, or a screenshot. The implementer's
returned output counts. A summary without that output does not. If the output
is missing, re-run the proof yourself before you file. Use the most direct
proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Proof is not automatically a permanent CI test. A temporary test that fails
  before the fix and passes after is valid proof; delete it before committing
  unless it clears the repo's testing bar (or, if the repo has none, guards a
  realistic user-facing regression that types, lint, and existing tests miss).
  Record ephemeral proof in the PR Verification note (`Tests kept: none` is
  fine).
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  PR when they help and you have a way to upload them.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- Required checks are green.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the default branch, and GitHub reports it as
  mergeable.

Merge with the method the repo uses. Check the allowed methods and recent merged
PRs. If the repo uses a merge queue or auto-merge, stay until GitHub reports the
PR as merged. Merge through branch protection as configured. Never use `--admin`
or other bypasses. You can ignore automated reviews that request "needs human
review" if you have high confidence in your changes.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that
it is waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex,
or the question tool your harness has. Put all the context in the question:
the PR link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
