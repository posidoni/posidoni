# GitHub profile of `posidoni`

**This repository is PUBLIC.** Anyone can read all of it: every commit on every branch, pull request titles and texts, CI
logs, and the agent files, this one included. Never write here secrets, private paths, colleagues' names, anything
internal to an employer, or names of private repositories or tools.

GitHub shows `README.md` on the owner's profile page, so `main` is live. `blog/` holds articles, `assets/` their
pictures.

## Editing

- The profile is short: no résumé, no badges, no links to the articles: those just stay in `blog/`.
- `README.md` ends with the contact links and the opinions disclaimer (small print in `<sub>`): keep both, and add
  contact data nowhere else.
- Plain Markdown. No generated statistics, decorative images or ornamental HTML, no "Open to work" banner and no hobbies
  section, unless the owner asks.
- Facts come from the owner or from this repository. Never invent, extrapolate or improve a claim or a number. If a fact
  looks stale or conflicts with what the owner says now, ask.
- Describe companies briefly and neutrally, without marketing language.
- The texts are in natural, direct English. Answer the owner in the language they write.

## Workflow

1. Read `README.md`, `git status` and the current diff before editing: somebody else's edits may be there.
2. Make the smallest change that does what was asked.
3. Run `mise run check`. CI runs the same command, with the tool versions pinned in `mise.toml`.
4. Show the owner the diff. Commit, push and open a pull request only after a yes: a pushed branch is already public.
5. `main` takes signed commits only and no force-push. Work on a branch and merge through a pull request.

The skill `profile-change` has the steps for a change that visitors see.

## Agent files

One source for every agent. Edit the source, never add a second copy of a text.

| Agent | Reads |
| --- | --- |
| Claude Code | `CLAUDE.md`, `.claude/rules/`, `.claude/skills/` |
| Antigravity | `AGENTS.md` (a link to `CLAUDE.md`); `.agents/*.json` point at `.claude/` |
| Codex | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md`, a short summary of this file |

Each instruction file, rule and skill says in its first 20 lines `This repository is PUBLIC`; the check enforces it.
