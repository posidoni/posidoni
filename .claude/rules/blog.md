---
# `paths` is read by Claude Code, `trigger` by Antigravity. Not `trigger: glob`: `agy -p` did not fire it on reading a file.
paths:
  - "blog/**"
  - "assets/**"
trigger: always_on
description: Articles in blog/ and their pictures in assets/
---

# Articles and pictures

**This repository is PUBLIC.** A push publishes an article and its pictures, also from a branch.

- The articles are the owner's own words in the first person. Change what was asked and keep the voice: add no claims,
  numbers or conclusions of your own.
- About an employer's product or system, write only what is already public: no internal names, numbers, architecture or
  screenshots of internal tools.
- Do not rename or move an article or a picture unless asked: links from other sites would break.
- Pictures go to `assets/` with no GPS, author or device metadata (`mise run check` looks). Open each new picture and
  look at it too: names, tokens, browser tabs and notifications are not metadata.
