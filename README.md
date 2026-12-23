# dotfiles

## Agent skills

`agents/skills/` holds skills in the [Agent Skills](https://agentskills.io) format.
Each harness reads the same `SKILL.md` files.

| Skill | Purpose |
| --- | --- |
| `pick-up-issue` | Implement a Jira or GitHub issue and move it to review when its PR and required checks qualify. |
| `create-pr` | Create or resume the intended PR, preserve reviewer edits, and verify the published revision. |
| `anti-surrender` | Check human understanding before code changes and before handoff: light by default, deeper on risk or novelty. |
| `explain-from-basics` | Explain a concept from an observable experience through one worked example. Supports brief explanations and pending checks. |
| `guided-practice` | Run one exercise or a resumable course, one question per turn. |
| `technical-writing` | Write technical procedures and explanations using self-contained guidance drawn from ASD-STE100 Issue 9 for English prose. |

`agents/openai.yaml` files hold Codex UI metadata. Other harnesses ignore them.

## Install and update

Install the full set with the [`skills` CLI](https://github.com/vercel-labs/skills). Codex reads the copy in `~/.agents/skills/` and Claude Code uses a symlink.

```bash
npx skills add rossilor95/dotfiles -g -s '*' -a claude-code -a codex -y
```

If you already installed skills from this repository globally, use discovery to add new skills such as `guided-practice` while updating the others.

```bash
npx skills update -g --source rossilor95/dotfiles --discover
```

An ordinary `skills update -g` updates skills already tracked. If your CLI lacks `--discover`, repeat the install command above. An installation of `socratic-tutor` from another source remains separate.

If a harness still loads an older copy, check for a same-name directory in `~/.claude/skills/` or `~/.codex/skills/`. Save any local edits before replacing it.
