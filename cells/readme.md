# Cells

This folder holds one file for each cell of SuperBenefit DAO that has been set up, `cells/<slug>.md`. The governance server reads each file on every push to `main`, reads the cell's members from Ethereum, and serves both at `/api/v1/cells/<slug>`. The governance site's [Cells page](https://governance.superbenefit.org/members/cells/) shows them. A cell that is a member but has no file is listed by the server, not on the Cells page.

A file starts with front matter:

```yaml
---
title: Example Cell
description: One or two sentences about the cell.
account: eip155:1:0x0000000000000000000000000000000000000000
members:
  source: safe
hosting: hosted
issue: 12
---
```

- `title`, `account`, `members` and `hosting` are required.
- `account` is the account that signs for the cell, with its checksum, after `eip155:1:` for Ethereum.
- `members.source` is `safe`: the members are the owners of the Safe at `account`. `members.cells` can list the slugs of cells that are members but don't sign for the Safe.
- `hosting` is `hosted`, or `self` with a `daoURI` for a cell that hosts its own DAOIP-2 document.
- `repo` names the cell's own governance repository on GitHub, as `owner/name`. The server then reads that repository's documents and cell files too.
- `website`, `avatar` and `issue` (the issue the file came from) are optional. `avatar` is the address of the cell's logo. Logos are kept in [governance-site](https://github.com/superbenefit/governance-site/tree/main/public/cell-logos).

Anything after the front matter is a longer description of the cell. The full definition is the [JSON Schema](https://governance.superbenefit.org/api/v1/cells/schema.json) the server publishes.

A team becomes a cell by proposal, as the [Cell Policy](../policies/operations/cell-policy.md) describes. To add or change a cell's file, start from the [Add a cell](https://github.com/superbenefit/governance/issues/new?template=6-cell-setup.yml) form. The `cell-setup` skill in [governance-server](https://github.com/superbenefit/governance-server/tree/main/.agents/skills/cell-setup) turns an issue into a file and checks it: `npm run -s check-cell -- <file>`. A file that isn't valid leaves the other cells as they are, and its error shows on the server's [status](https://governance.superbenefit.org/api/v1/status).

This file is a note for people working in the repository. The governance server doesn't read it.
