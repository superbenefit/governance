# AGENTS.md

This repository holds SuperBenefit's governance documents: agreements, policies and the proposal archive, as Markdown. It has no code, no package.json and no build. The site at governance-site pulls it in as a git submodule at `src/content/governance` and renders it with Starlight.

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

On governance-site's `feature/relaunch` branch, the content collection reads `index.md`, `agreements/**/*.md`, `policies/**/*.md` and `proposals/templates/*.md`, and skips every `readme.md` and `README.md`. The site also renders `CODE_OF_CONDUCT.md` at `/code-of-conduct/` and `CONTRIBUTING.md` at `/contributing/`. Other files, including the rest of `proposals/`, are not published there. Starlight's docs schema requires a `title` in each published file's front matter; `description` is optional.

## Workflows

- `notify-site.yml`: on a push to `main` that changes a Markdown file other than a readme, sends a `governance-updated` repository dispatch to superbenefit/governance-site. That repo's `update-submodule.yml` then opens a pull request that moves the submodule to the latest commit. The dispatch needs the `GOVERNANCE_SITE_PAT` secret in this repo.
- `check.yml`: on pull requests, fails if a published file has no front matter or no `title`.
- Dependabot (`.github/dependabot.yml`) updates the GitHub Actions versions.

## Rules

- Every published file starts with a YAML front matter block that has `title` and, where it helps, `description`.
- Don't change the wording of an agreement or policy unless the task asks for it. A person reviews every change before it merges.
- `readme.md` files are notes for maintainers and are not published; keep site-facing text in `index.md` and the policy files.
