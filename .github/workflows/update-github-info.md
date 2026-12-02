---
name: update-github-info
description: Refresh the GitHub Info page with practical updates from official GitHub sources.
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
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch:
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

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Web-fetch both official sources on every run:

- https://github.blog/latest/
- https://github.blog/changelog/

Select only recent, factual updates that help developers learn GitHub faster.
Keep summaries short and practical, follow Mona's editorial notes, and cite the
specific GitHub Blog or Changelog source with a link for every sourced update.
Update only `site/content/github-info.md`; preserve its useful existing guidance
and replace stale items rather than appending an uncurated list. Do not infer
facts beyond the fetched sources.

When there is a useful, supported update, open one pull request targeting `main`
for Mona to review. Submit it only through the configured
`create-pull-request` safe output; do not write directly to `main` or use direct
GitHub write operations. If neither source provides a useful update, or the
required notes or source pages cannot be read, make no changes and call `noop`
or `report_incomplete` with a brief reason, respectively.
