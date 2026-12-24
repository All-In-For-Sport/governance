# Cells

This folder holds one file for each cell of All In For Sport that has been set up, `cells/<slug>.md`. SuperBenefit's governance server reads each file on every push to `main`, reads the cell's members from Ethereum, and serves both at `https://governance.superbenefit.org/api/v1/cells/<slug>`. The [Operational Cells page](https://docs.allinforsport.org/overview/operations/cells/) shows them.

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
- `hosting` is `hosted` when SuperBenefit's server hosts the cell's DAOIP-2 document, or `self` with a `daoURI` when the cell hosts its own.
- `website`, `avatar` and `issue` (the issue the file came from) are optional.

A cell keeps one file, in one repository. All In For Sport's own file is [`cells/aifs.md`](https://github.com/superbenefit/governance/blob/main/cells/aifs.md) in superbenefit/governance.

Anything after the front matter is a longer description of the cell. The full definition is the [JSON Schema](https://governance.superbenefit.org/api/v1/cells/schema.json) the server publishes.

To add or change a cell, start from the [Add a cell](https://github.com/All-In-For-Sport/governance/issues/new?template=cell-setup.yml) form. The `cell-setup` skill in SuperBenefit's [governance-server](https://github.com/superbenefit/governance-server/tree/main/.agents/skills/cell-setup) turns an issue into a file and checks it. A file that isn't valid leaves the other cells as they are, and its error shows on the server's [status](https://governance.superbenefit.org/api/v1/status).

This file is a note for people working in the repository. The governance server doesn't read it.
