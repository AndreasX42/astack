---
name: code-review
description: Trigger this if the user says 'code review'.
---

# Code Review

Review the changes since a fixed point on two axes, in two fresh read-only
subagents, then report the axes side by side. You do not edit the checkout.
When `full-send` or `full-stop` spawned you, follow this skill the same way.

- **Spec:** missing, partial, or extra behavior versus the request or spec.
- **Standards:** breaks of this repo's documented standards, plus the smell
  baseline below. A documented repo standard wins over the baseline. Baseline
  smells are judgement calls. Style-only notes and new-feature ideas are nits.
  Skip anything tooling already enforces. Do not flag missing permanent tests
  on a narrow fix, UI polish, or an exotic edge when the author shows
  verification proof. Flag low-value or redundant new tests.

Both axis agents use the model you were given. If you were not given one, use
your own model. They do not have `models.yaml` slots. Pass that model through,
including `provider`, `fast`, `thinking`, and `context` when you have them.

## Fixed point

The caller passes it: a commit, branch, tag, or merge-base. For `full-send`
and `full-stop`, that is the merge-base with the default branch, and the diff
includes uncommitted work when that work is part of the change. If the user
invoked this skill and did not name a fixed point, ask once.

Confirm the ref resolves (`git rev-parse`) and the diff is non-empty before
you spawn anyone. A bad ref or an empty diff stops here.

- `git diff <fixed-point>`
- `git ls-files --others --exclude-standard`
- `git log <fixed-point>..HEAD --oneline`

## Spec source

Use the first one that exists:

1. The brief the parent passed, usually the user's request.
2. Issue references in the commit messages.
3. A path the user named.
4. A matching file under `docs/`, `specs/`, or `.scratch/`.

If none, and a parent spawned you, skip Spec and report "no spec available".
If the user invoked you directly, ask once. If they say there is no spec,
skip Spec.

## Standards sources

Search the repo for files that document how code should be written. Include
`CODING_STANDARDS.md` and `CONTRIBUTING.md` when they exist.

On top of those, the standards agent always has this smell baseline. Each one
is a judgement call. Name the smell and quote the hunk.

- **Mysterious Name.** A name that hides what the thing is. Rename it.
- **Duplicated Code.** The same logic twice in the change. Keep one copy.
- **Feature Envy.** Code that uses another object's data more than its own.
  Move it toward that data.
- **Data Clumps.** The same fields traveling together. Give them one type.
- **Primitive Obsession.** A string or number standing in for a domain idea.
  Give it a type.
- **Repeated Switches.** The same branch on the same type in more than one
  place. Share one path.
- **Shotgun Surgery.** One change scattered across the diff. Gather it.
- **Divergent Change.** One module edited for unrelated reasons. Split it.
- **Speculative Generality.** Abstraction the request does not need. Delete it.
- **Message Chains.** A long call chain the caller should not depend on. Hide
  it behind one call.
- **Middle Man.** A function that only forwards. Call the real target.
- **Refused Bequest.** An implementer that ignores most of what it inherits.
  Prefer composition.

## Spawn

Start both axis agents together, in the foreground, each with a fresh context.
They are read-only and must not edit the checkout.

Give the standards agent the diff commands, the commit list, the standards
files, and the smell baseline in full. Ask it to cite each documented break
(file and rule) and to label smells as judgement calls. Under 400 words.

Give the spec agent the diff commands, the commit list, and the spec. Ask it
for requirements that are missing or partial, behavior that was not asked for,
and behavior that looks implemented but wrong. Quote the spec for each
finding. Under 400 words.

If you cannot spawn the axis agents, review both axes yourself, still as
separate sections, and say so.

## Report

Put the two reports under `## Standards` and `## Spec`. Keep them verbatim or
lightly cleaned. Do not merge or rerank findings. End with the finding count
on each axis and the worst issue within that axis. Do not collapse the axes
into one score.
