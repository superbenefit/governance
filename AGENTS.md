# AGENTS.md

This repository holds SuperBenefit's governance documents: agreements, policies and the proposal archive, as Markdown. It has no code, no package.json and no build. The governance server (superbenefit/governance-server) loads the published documents on every push to `main`, through this repository's push webhook, and serves them at `/api/v1/documents`. When they change, it starts a build of governance-site, which renders them with Starlight.

## Layout

| Path | Contents |
|---|---|
| `index.md` | Home page of the governance docs |
| `agreements/` | `community/` and `dao/` agreements (including the DAO operating agreement) |
| `policies/` | `metagovernance/` (voting, proposal, amendment, dispute, General Circle, `state/`), `operations/`, `platforms/` (including `hats/`) |
| `proposals/` | Proposal archive (index and readme only today) |
| `readme.md` in each folder | Maintainer notes for that folder |
| `README.md`, `CONTRIBUTING.md`, `GOVERNANCE.md`, `CODE_OF_CONDUCT.md` | Repository documents |
| `config.json` | `showSidebar: true` |

## What the site publishes

The server publishes `index.md`, `agreements/**/*.md`, `policies/**/*.md`, `proposals/templates/*.md`, `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md`, and skips every `readme.md` and `README.md`. The site renders `CODE_OF_CONDUCT.md` at `/code-of-conduct/` and `CONTRIBUTING.md` at `/contributing/`. Other files, including the rest of `proposals/`, are not published. Each published file needs YAML front matter with a `title`; `description` is optional. If one doesn't have it, the server keeps the last good set of documents and shows the error on `/api/v1/status`.

## Workflows

- `check.yml`: on pull requests, fails if a published file has no front matter or no `title`.
- Dependabot (`.github/dependabot.yml`) updates the GitHub Actions versions.

## Rules

- Every published file starts with a YAML front matter block that has `title` and, where it helps, `description`.
- Don't change the wording of an agreement or policy unless the task asks for it. A person reviews every change before it merges.
- `readme.md` files are notes for maintainers and are not published; keep site-facing text in `index.md` and the policy files.
