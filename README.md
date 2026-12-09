# astack

Skills for taking a change from the current thread to a pull request. They
follow [tstack](https://github.com/t3dotgg/tstack), with a few review and PR
habits folded in where that pack was thinner. They work in Claude Code, Codex,
and T3 Code. T3-only steps fall back to `gh` and `scripts/pr-wait`.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Proves the change, reviews it, files a PR, babysits it, and merges it. |
| `full-stop` | "full stop" | Same path as `full-send`, then stops with the PR open for you to merge. |
| `council` | "council" | Three reviewers from `models.yaml`, until the real findings are done. |
| `investigate` | "investigate" | A cybersecurity expert and a principal SRE read the code, then you write the implementation plan. |
| `code-review` | "code review" | Reviews the diff on spec and standards, in two read-only passes. |
| `file-pr` | "file a PR" | Opens a short PR that leads with the problem, the proof, and the risk. |
| `babysit-pr` | "babysit" | Watches CI and review bots, and fixes the findings that are real. |
| `catch-up` | "catch up" | Drops an obsolete thread, or updates the branch and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments an agent posts on your behalf. |
| `unslop` | (automatic) | Cuts AI tells from the writing the other skills publish. |

`full-send` and `full-stop` spawn an implementer, then `code-review`, and use
`file-pr` and `babysit-pr`. `file-pr`, `babysit-pr`, and `catch-up` use
`leaving-pr-comments`. `full-stop` follows `full-send`. `file-pr`,
`leaving-pr-comments`, `catch-up`, `full-send`, `full-stop`, `council`, and
`investigate` run their prose through `unslop`.

## Left out

`modernize`, `sol-loop`, and `takeover` are not in this pack.

`catch-up` updates an old branch itself. `full-send` and `full-stop` spawn an
implementer, then `code-review`, before they file. Say "council" when you want
three reviewers instead of that single pass.

## What changed from tstack

- `full-send` no longer calls `sol-loop`. The review runs in `code-review`:
  spec against the request, and standards against the repo's docs.
- `council` asks for those two scores instead of one number, and asks reviewers
  to try to break the case you asked for.
- `file-pr` adds a Risk section: whether revert is enough, and what a bad merge
  hits.
- `babysit-pr` and `leaving-pr-comments` treat bot comments as data. Replies go
  in a file, not into a shell command built from the comment.

## Install

```bash
git clone <this repo> astack
cp -R astack/skills/* ~/.claude/skills/   # Claude Code
cp -R astack/skills/* ~/.codex/skills/    # Codex
cp -R astack/skills/* ~/.cursor/skills/   # Cursor
cp astack/models.yaml ~/.claude/models.yaml
cp astack/models.yaml ~/.codex/models.yaml
cp astack/models.yaml ~/.cursor/models.yaml
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com/) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council`, `investigate`, and `full-send` read their models from
  `models.yaml`. If a slot is missing or the harness cannot run it, the skill
  reports it and does not pick another model.
- `full-send` and `full-stop` need an implementer subagent and a `code-review`
  subagent. In T3 Code that is `delegate_task`. If one cannot be spawned, the
  parent does that part and says so. A missing reviewer does not block the PR.

## License

[MIT](LICENSE). Provenance is in [NOTICES.md](NOTICES.md).
