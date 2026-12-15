---
title: Proposal Archive Template
description: The format for recording a decided proposal in the governance repository
---

Use this template to record a proposal once it has been decided, whether it passed or not. Each record is a Markdown file in `proposals/`, named with the decision date and a short title, for example `2026-03-15-general-circle-formation.md`.

The governance site already shows every on-chain proposal, with its votes and actions, and SuperBenefit's earlier Snapshot proposals. The record here adds what the chain doesn't hold: the full proposal text as discussed, where it was discussed, and what was done afterwards.

## What a record includes

- **Title and summary:** the proposal's title as submitted and one sentence on what it does.
- **Type:** treasury, protocol or metagovernance, from the proposal's `Proposal type:` line.
- **Proposed by:** who wrote and submitted it.
- **Body:** which body decided it: Community Governance, Operational Governance, the General Circle or an admin.
- **Discussion:** the GitHub issue where it was drafted and discussed.
- **Decision:** its page on the [governance site](https://governance.superbenefit.org/proposals/), or the off-chain record where the body decided off-chain.
- **Outcome:** passed, rejected or withdrawn, with the vote result.
- **Changes:** the pull requests that changed agreements or policies because of it.
- **Implementation:** what was done and whether it is finished.

## Template

```markdown
---
title: [Proposal title]
description: [One sentence on what the proposal does]
---

**Type:** [Treasury / Protocol / Metagovernance]
**Proposed by:** [Name or address]
**Body:** [Community Governance / Operational Governance / General Circle / Admin]
**Discussion:** [Link to the GitHub issue]
**Decision:** [Link to the proposal on the governance site]
**Outcome:** [Passed / Rejected / Withdrawn], [vote result]

## Proposal

[The full proposal text as it was decided]

## Changes

- [Link to each pull request that changed an agreement or policy]

## Implementation

[What was done, and whether it is finished]
```
