---
name: update-github-info
description: Keep Mona's GitHub Info page current with concise, practical, source-linked updates from official GitHub Blog and Changelog content.
intent: Keep Mona's GitHub Info page useful to developers with current, practical guidance backed by official GitHub Blog and Changelog sources.
strict: true
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
network:
  allowed:
    - defaults
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    base-branch: main
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use the
web-fetch tool to read both:

- https://github.blog/latest/
- https://github.blog/changelog/

Identify only recent items that are relevant to Mona's practical developer
guidance and the page's existing themes. Update `site/content/github-info.md`
with concise summaries, preserving its structure and editorial angle. Link each
new claim to its original GitHub Blog or Changelog source. Do not copy lengthy
source passages, invent details, or edit any other file.

If either source cannot be accessed or the available evidence is insufficient to
make a meaningful update, use `report_incomplete` rather than guessing. If there
are no relevant new updates or the page already reflects them, use `noop` with a
brief reason.

When the page changes, use the configured `create-pull-request` safe output to
open one pull request against `main` for Mona to review. Summarize the updates
and link their sources in the pull request description. Never write directly to
`main`.
