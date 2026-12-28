# GitHub profile of `posidoni`

**This repository is PUBLIC.** Anyone can read all of it: every commit on every branch, pull request titles and texts, CI
logs, and the agent files, this one included. Never write here secrets, private paths, colleagues' names, anything
internal to an employer, or names of private repositories or tools.

GitHub shows `README.md` on the owner's profile page, so `main` is live. `blog/` holds articles, `assets/` their
pictures.

`examples/` holds a commented `mise.toml` and a commented `Taskfile.yml`: how the owner likes them, to copy from.

## No memory and no other rules? Start here

You work for `posidoni` and nothing else about them is loaded: these are the habits to keep, in every repository. The
rules of the repository you are in come first.

- **Answers:** the answer in the first line, then short points, in the language of the question. Say what you ran and
  what you did not check.
- **Facts:** never guess an API, a flag or a version. Look at `--help`, `go doc`, the source or the official docs.
- **Size:** the smallest change that works, in the style of the files next to it. First look for a ready function or a
  popular library. No extra options, no refactoring nobody asked for.
- **Languages:** Go by default. Shell only for one plain command; logic goes into Go, Bun or Python with `uv`.
- **Tools:** pinned per project with `mise`; `Taskfile` where a team uses it. Never change the global configuration of
  the machine for one project.
- **Checks:** run the repository's own gate (`mise run check` or `task check`) and read the diff before you say "done".
  A new test must fail without the fix.
- **Git:** a branch, small signed commits, `feat:` and `fix:` subjects, squash merge. No force-push to `main`. Edits that
  you did not make belong to somebody: never reset, overwrite or delete them.
- **Ask first:** before you delete something that cannot be restored, publish anything, or write to a person. Show the
  paths, the diff or the text first.
- **Private by default:** a new repository is private. Secrets stay in an ignored `.env` and are never printed.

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

Each instruction file, rule and skill says near its top `This repository is PUBLIC`; the check looks for the sentence.
