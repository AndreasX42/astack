---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. Read their models from the `council` list in `models.yaml`, in
order, one slot per delegate. The file is in the parent of the `skills`
directory that contains this skill. Do not read a `models.yaml` in the target
repo. Pass each slot's `provider`, `model`, `fast`, `thinking`, and `context`
through to the harness. If the user's instructions name council members, use
those instead of the file.

In T3 Code, use `orchestrator_capabilities` to resolve the slots, then
`delegate_task` to start one delegate per slot in parallel. Elsewhere, use
the harness's subagent tools and the listed model that matches the slot. If
the file, a slot, or a field is missing, or a named member is unavailable,
report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate to try to break the case the user asked
for, then score two axes out of 10:
- **Spec:** missing, partial, or extra behavior versus the request.
- **Standards:** bugs in the intended case, and breaks of this repo's
  documented standards. Style-only notes are nits, not a failed axis.
Record both scores. Do not collapse them into one number. A finding that only
proposes a new feature is a nit.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Run that prose through the `unslop` skill. Keep the score table.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | spec 7 / standards 8 | spec 9 / standards 9 |
| GPT Sol | spec 8 / standards 8 | spec 10 / standards 10 |
| Gemini Pro | spec 7 / standards 9 | spec 9 / standards 9 |
```

Name each delegate with the model from its slot, not the sample names above.
If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only. Run that
prose through the `unslop` skill. Keep the score table.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.
