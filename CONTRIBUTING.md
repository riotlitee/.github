# Contributing to RiotLitee

## Pull requests

Use a short-lived feature or fix branch and open a pull request into the repository's default branch. Keep each change focused and describe the resulting behavior and why it is needed. Source changes must go through a pull request and the repository's required CI checks, including changes by administrators. Resolve review conversations before merging. Squash merges are recommended for focused changes; use the merge methods enabled by the repository. Merged branches are deleted automatically where configured.

## Project documentation and checks

Start with the project's README and its `docs/` folder for setup, architecture, and checks. A repository's own `CONTRIBUTING.md` or agent instructions (`CLAUDE.md`, `AGENTS.md`) take precedence over this guide. Run the relevant checks before opening a pull request, and state anything that could not be verified. Keep lockfiles synchronized with dependency changes.

## Riot Games content

These are fan projects under Riot Games' ["Legal Jibber Jabber" policy](https://www.riotgames.com/en/legal). Keep them free to use, don't use Riot logos or trademarks beyond what the policy allows, and keep each project's notice that Riot Games does not endorse or sponsor it where users will see it.

Use only data you are allowed to use and redistribute. Respect each data source's terms and rate limits, identify automated clients with a User-Agent that links to the repository, and keep API keys and bot credentials in Actions secrets, never in the repository.

## Issues and security

Report bugs and propose features through issues in the affected repository. For a vulnerability, use the repository's private vulnerability reporting when it is enabled. Otherwise, open an issue asking for a private contact, without posting sensitive details publicly.

## Shared community repository

The `riotlitee/.github` repository hosts this guide, the default `PULL_REQUEST_TEMPLATE.md`, and the organization profile in `profile/README.md`. GitHub uses them in any repository that has no file of its own. Its `.github/rulesets/main.json` describes protection for this repository alone; it does not configure other repositories.

This repository contains community documents rather than application code and has no CI workflow. Review Markdown links and content before merging. Changes to shared guidance should apply across projects; keep project commands and data contracts in the affected repository.
