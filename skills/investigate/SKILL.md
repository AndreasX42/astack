---
name: investigate
description: Trigger this if the user says 'investigate'.
---

# Investigate

Before you implement, send the question to two read-only specialists and
write the implementation plan from what they find. You are the orchestrator.
Do not implement in this skill.

Restate the user's question or implementation task in one sentence. Give both
delegates that sentence, the repo, and any paths or constraints the user
named. Launch both in parallel. They read the code and recommend how to
build it. You check their claims against the code and write the plan.

Use exactly these two roles. Do not add a third. Do not swap them. Read their
models from `models.yaml` in the parent of the `skills` directory that
contains this skill. Do not read a `models.yaml` in the target repo.
`cybersecurity` uses the `investigate.cybersecurity` slot. `principal-sre`
uses `investigate.principal-sre`. Pass `provider`, `model`, `fast`,
`thinking`, and `context` through to the harness. If the user names models,
use those models. The roles stay these two.

- **Cybersecurity expert.** Trust boundaries, authn/z, secrets, injection,
  data exposure, and abuse of the proposed change. Name the risk and the
  mitigation. No exploit steps, payloads, or attack procedures.
- **Principal SRE.** Failure modes, rollout and rollback, observability,
  load, and the blast radius of a bad deploy.

In T3 Code, use `orchestrator_capabilities` to resolve the slots, then
`delegate_task` to start one delegate per role in parallel. Elsewhere, use
the harness's subagent tools. In Cursor, use `Task` with
`subagent_type: generalPurpose` and the listed model that matches the slot,
both calls in one message. Do not use the `security-review` subagent. This is
a design investigation, not a diff security review.

If the file, a slot, or a field is missing, or the harness cannot run that
model, report it and do not launch that role on another model.

Each delegate is read-only and must not edit the checkout. Ask each for:

- The recommendation.
- Why, with file paths.
- Risks in their role.
- What they would not do.
- Questions that actually block the plan.

When a result arrives, check it against the code while the other delegate
runs. Verify cited paths before you adopt a finding. Drop anything you
cannot confirm. Do not edit files while they run.

Write the plan in the final reply. Run it through the `unslop` skill. Keep
this section list:

- The one-sentence question.
- Each role's recommendation, with the model.
- Agreements.
- Disagreements, and your decision.
- Ordered implementation steps: files and behavior.
- Out of scope.
- How to verify.
- Blocking questions only.

Keep scope to the question. A specialist asking for a new platform is a nit
unless it blocks the task. Stop at the plan. Implement only when the same
request already asked you to build it. Then follow the plan. Do not reopen
settled disagreements.
