---
name: profile-change
description: Change and publish what visitors of this GitHub profile see (README.md, blog/, assets/). Use when asked to add, edit or remove profile text, an article or a picture. Don't use for CI or agent files.
---

# Change the profile

**This repository is PUBLIC.** A pushed branch and a pull request text are already published.

1. Read what you change, then `git status --short` and `git diff`. Keep edits that are not yours.

2. On `main`, start a branch first: `git switch -c <branch>`.

3. Edit. The rules are in `CLAUDE.md`, for articles and pictures also in `.claude/rules/blog.md`.

4. Run `mise run check` and fix what it reports.

5. Render it as GitHub does and look at `tmp/render.html` in a browser (for an article replace `README.md` in the
   command, and `../` by `../blog/`). Mermaid diagrams stay code there, only github.com draws them:

   ```bash
   mkdir -p tmp && { echo '<meta charset="utf-8"><base href="../">'; gh api markdown -F text=@README.md; } > tmp/render.html
   ```

6. Show the owner the diff, new files included, and the render. Stop here until the owner says yes.

7. After the yes: commit only your files (signed), push the branch, open a pull request, wait for the `check` job, merge.

8. Open <https://github.com/posidoni> and look at the live page.
