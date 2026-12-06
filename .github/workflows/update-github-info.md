---
name: update-github-info
description: Find practical, recent GitHub guidance and propose reviewed updates to the GitHub Info website.
intent: Keep Mona's GitHub Info website current with concise, source-backed guidance useful to developers.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
  model: claude-sonnet-4
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    base-branch: main
    draft: false
    reviewers:
      - mona
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Use the `web-fetch` tool to fetch both
`https://github.blog/latest/` and `https://github.blog/changelog/`, as well as
`https://awesome-copilot.github.com/workflows/`.

Identify recent, verified updates that give developers practical GitHub
guidance and fit the site's existing themes. Keep summaries short, preserve
useful existing content, avoid duplicates, and link each addition to its
original GitHub Blog, Changelog, or Awesome Copilot workflows source.

Edit only `site/content/github-info.md`. If any source cannot be fetched or
there is not enough evidence to make a useful update, do not guess; call
`report_incomplete` and stop without editing or opening a PR. If no meaningful
new information needs to be added, use `noop` with a brief reason.

When the file changes, use the configured `create-pull-request` safe output to
open a non-draft pull request against `main` for Mona to review. Include a
concise summary and the source links in the PR description. Do not write
directly to `main` or use any other method to create or push changes.
Keep at most one open update PR at a time so Mona can review it before another
is proposed.
