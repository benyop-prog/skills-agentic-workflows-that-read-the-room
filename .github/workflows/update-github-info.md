---
name: update-github-info
description: Refresh the GitHub Info page with concise, practical guidance from official GitHub sources.
intent: Keep Mona's GitHub Info page current with concise, practical, source-backed guidance for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-4.1
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers:
      - mona
    base-branch: main
    draft: false
---

# Update GitHub Info

For every run:

- Read `notes/mona-notes.md` and the current `site/content/github-info.md`.
- Use web-fetch to read the GitHub Blog: https://github.blog/latest/
- Use web-fetch to read the GitHub Changelog: https://github.blog/changelog/
- Use web-fetch to read Awesome Copilot workflows:
  https://awesome-copilot.github.com/workflows/
- Update only `site/content/github-info.md` with recent, factual items from
  these sources that help developers learn GitHub faster. Keep summaries short
  and practical, follow Mona's editorial notes, cite the source link for every
  sourced update, preserve useful existing guidance, and replace stale items
  rather than appending an uncurated list. Do not infer facts beyond the sources.
- When there is a useful, supported update, open one pull request.
- Open a pull request for Mona to review.
- Target `main` and use the configured `create-pull-request` `safe-outputs`
  operation; do not write directly to `main` or use direct GitHub write
  operations.
- If none of the sources provides a useful update, make no changes and call
  `noop` with a brief reason. If the notes or any source cannot be read, make no
  changes and call `report_incomplete` with a brief reason.
