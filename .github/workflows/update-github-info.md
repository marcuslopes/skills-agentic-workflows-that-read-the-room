---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced updates from the GitHub Blog and Changelog.
intent: Keep the GitHub Info page practically useful and accurate for developers through timely, source-backed updates.
model: gpt-6-luna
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
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` first. Use the web-fetch tool to read each of these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify only recent, relevant items that add practical value for developers and fit the site's editorial angle. Verify every proposed detail against its official source and include a direct source link in the page. Keep the page concise, preserve useful existing information, and do not invent facts or make unsupported claims.

Edit only `site/content/github-info.md`. If the sources provide no worthwhile update, or the page already reflects the relevant information, leave the file unchanged and call `noop` with a brief reason.

When you make a substantive update, create one pull request using the configured safe output, with a concise summary and source links. Request Mona's review. Do not write to GitHub directly or use a shell/API-based write path.
