---
title: Contributing to SuperBenefit's governance
description: How to discuss, propose and record changes to SuperBenefit's agreements and policies
---

The [governance repository](https://github.com/superbenefit/governance) on GitHub is the official record of SuperBenefit's agreements and policies. The [governance site](https://governance.superbenefit.org/proposals/) is the official record of decided proposals. This guide covers how to take part in changing them and how the records are kept.

## Discussing and proposing changes

SuperBenefit discusses governance in issues in the governance repository and on [SuperBenefit's Discord](https://discord.gg/DMezXT7UAt). Draft proposals are issues there too. To start one, [open a new issue](https://github.com/superbenefit/governance/issues/new/choose) and choose the form that fits: a treasury, protocol or metagovernance proposal, a policy update, or an agreement update. Each form follows the repository's own templates and policies, so the draft is ready to submit once the discussion settles.

When a discussion moves forward on Discord, add what was said or decided there as a comment on the matching issue, with a link to the Discord message. The issue then holds the whole record, which helps anyone who joins the discussion later and anyone archiving the proposal.

Changes to the documents themselves are made in a pull request. The pull request template asks which issue it comes from and which decision approves it. A pull request that changes an agreement or policy is merged only once that decision has been made; corrections that don't change meaning can be merged directly.

## Who decides what

SuperBenefit has two areas of governance.

- **Community governance** includes everyone who takes part in SuperBenefit. It covers matters that affect the wider community, its culture and its shared values, including the community agreements and community policies.
- **Operational governance** is SuperBenefit DAO's. Its members are Cells, the teams that carry out SuperBenefit's work, and only Cells vote. Individuals take part as contributors through a Cell. It covers resources, projects and how the organization is structured, including the DAO agreements and operational policies.

A change to an agreement or policy has to come from the area that owns it. A change that affects both needs approval from both. Governing bodies can delegate policy decisions in their area to roles, which can then make those changes without a full proposal. [GOVERNANCE.md](https://github.com/superbenefit/governance/blob/main/GOVERNANCE.md) describes the bodies and how they vote.

## What needs approval

The [Repository Update Policy](policies/metagovernance/state/repository-update-policy.md) sets out which changes need a governance decision:

- **Agreements, policies and governance structures** change only after the governing body that owns them approves the change.
- **Contact details, project status and other organizational information** can be updated by maintainers directly, as long as they tell the community where governance is discussed.
- **Typos, broken links and formatting** can be fixed directly, as long as the meaning doesn't change.

Maintainers check that every change matches the decision that approved it.

## Writing and file names

Write plainly and briefly. Say what the rule is, who it applies to and who decides. Use headings and lists where they make a document easier to read.

Use lowercase file names with hyphens. Put a new document in the folder of the area that governs it.

Commit messages say what changed and why, and name the proposal or decision behind the change:

```txt
Update [document name]: [brief description]

[Optional longer explanation]
[Reference to proposal/decision number]
```

## Recording decided proposals

The [governance site](https://governance.superbenefit.org/proposals/) is the official record of decided proposals, with their text, votes and actions. Nothing needs to be copied into the governance repository. Link the proposal's issue in its description, and link each pull request it leads to back to the issue and to the proposal's page on the site. [Proposal Records](policies/metagovernance/state/proposal-archive-template.md) has the details.

## Questions

Ask in a [GitHub issue](https://github.com/superbenefit/governance/issues) or on [SuperBenefit's Discord](https://discord.gg/DMezXT7UAt).
