# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent highlights

- **GitHub Apps can trust Actions workflows (December 18, 2026, public preview).** A workflow can exchange its OIDC token for a short-lived installation token, which reduces the need to store and rotate the app's private key. Use `actions/create-github-app-token` v3.5.0 or later, grant `id-token: write`, and set up a workload federation policy on the app. The preview covers private apps and workflows in the owning organization. Source: [GitHub Changelog](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- **GitHub Agentic Workflows are generally available (October 28, 2026).** Write automation as natural-language Markdown. It compiles to standard Actions YAML, runs with read-only permissions by default, and can use GitHub Copilot or another coding agent. The default Copilot CLI engine requires a Copilot license. Source: [GitHub Changelog](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)
- **Agent skills, in practice (November 12, 2026).** A skill is a versioned directory centered on a `SKILL.md` file that describes when and how to do a repeatable task. Skills share instructions, not access: the environment that runs a skill still provides its tools, credentials, and permissions. Source: [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/)
