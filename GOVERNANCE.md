---
title: SuperBenefit governance
description: Who governs SuperBenefit, the roles people hold in it, and how decisions are made
---

This is SuperBenefit's governance document. It explains who makes decisions, what each role means and how decisions are made. Under the [DAOIP-2 standard](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-2.md), SuperBenefit DAO's daoURI document gives this file as its `governanceURI`, so tools that read the DAO's record can show it.

The policies are being prepared for adoption in Revolution 3, the next version of SuperBenefit's governance. The Operating Agreement filed on September 17, 2025 is in effect.

SuperBenefit is a purpose-aligned network of small, autonomous teams using emerging technologies for systems transformation. SuperBenefit DAO is its operational body: SuperBenefit DAO LLC, a non-profit Marshall Islands DAO LLC set up by its [Operating Agreement](https://github.com/superbenefit/governance/blob/main/agreements/dao/operating-agreement.md).

## Who decides

SuperBenefit DAO is an Aragon OSx DAO on Ethereum, `sb.dao.eth`, at address `0x652Bfd63FE50Ea2F6D0163a7FAF1E8f21C2870CD`. Each governing body has a contract on it, which holds the body's members, their voting power and its rules.

| Body | Who is in it | What it can do | How it decides |
| --- | --- | --- | --- |
| Operational Governance | The cells, which are SuperBenefit DAO's members | Anything SuperBenefit DAO can do | Every cell approves, each through its own multisig |
| General Circle | Delegates from the cells and from SuperBenefit | Anything SuperBenefit DAO can do | Its delegates approve, in the number its contract sets |
| Community Governance | Everyone in the community with delegated $SPRB | Decides on culture, shared values, the community agreements and the DAO's metadata | A vote of delegated $SPRB, by the rules its contract sets |

The cells and the General Circle share the same authority, and neither waits for the other. Normally the General Circle votes for the cells, and the cells can vote directly when they need to.

The [governance site](https://governance.superbenefit.org) shows each body's current members, rules and votes. The governance server publishes the same data, starting from <https://governance.superbenefit.org/api/v1/dao>.

## Roles

A role is a set of responsibilities and permissions that a person, a team or a body holds in SuperBenefit, and answers for. Someone can hold more than one, and each new role adds to the commitments they already have.

These are SuperBenefit's roles. A cell can also define roles of its own, and lists them in its cell state.

### Community member

- **Who:** anyone who takes part in SuperBenefit's spaces.
- **Starts:** when they join in.
- **Can:** take part in discussions and events, and vote in Community Governance with delegated $SPRB.
- **Takes on:** the Community Agreements, which include the Code of Conduct.
- **Ends:** when they stop taking part.

### Contributor

- **Who:** a person who takes part in SuperBenefit DAO through a cell.
- **Starts:** when a cell accepts them and they meet the [Contributor Eligibility Policy](https://github.com/superbenefit/governance/blob/main/policies/operations/contributor-eligibility.md). It asks them to hold as much $SPRB as it takes to make a proposal.
- **Can:** work in the cell and take part in its decisions, which is how contributors take part in the DAO's votes.
- **Takes on:** the Operating Agreement and the DAO's policies. They answer to their cell for their work.
- **Ends:** when they leave the cell or no longer meet the requirements in the Contributor Eligibility Policy.

### Cell

- **Who:** a team with its own multisig wallet.
- **Starts:** when the General Circle, or the cells in consensus, adds its multisig to the Operational Governance contract. That makes it a member of SuperBenefit DAO.
- **Can:** run its own work, choose its contributors and vote in SuperBenefit DAO. The cells in consensus can make any decision for the DAO.
- **Takes on:** the Operating Agreement, the Community Agreements and the DAO's policies, for its own work and its contributors.
- **Ends:** when its multisig is removed from that contract, because it leaves or is removed as the Cell Policy describes.

### General Circle

- **Who:** delegates from the cells and from SuperBenefit, who hold this role together. Its contract shows who they are.
- **Starts:** for each delegate, when the General Circle or the cells in consensus vote them in.
- **Can:** vote for the cells, and make any decision for SuperBenefit DAO with the approvals its contract sets.
- **Takes on:** coordinating across the cells, settling disputes, answering messages sent to SuperBenefit, and any work that nobody else has been given. It reports on its work at least once a year.
- **Ends:** for each delegate, when they step down or are voted out.

The General Circle does most of the work of running the DAO. That work is sorted into workstreams, such as governance, and knowledge stewardship, which includes the websites.

### Admin

- **Who:** volunteers from the General Circle.
- **Starts:** it was set up with the governance contracts.
- **Can:** act alone through the contracts, to help people use them, to correct errors and, as a last resort, when a governing body isn't working.
- **Takes on:** using that access for nothing else, and explaining each use in public.
- **Ends:** once the governing bodies are running themselves with the contracts. This role is temporary.

## How decisions are made

The [Decision-Making Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/decision-making-policy.md) says what counts as a major decision. Major decisions go through a proposal and a vote in Aragon. Everything else is a minor decision, which the team responsible makes in its own way and logs in its chat.

A proposal goes through four steps. The [Proposal Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/proposal-policy.md) says how to write one.

1. **Propose.** Start an issue in the [governance repository](https://github.com/superbenefit/governance/issues/new/choose) and discuss it there and on [SuperBenefit's Discord](https://discord.gg/DMezXT7UAt). If the proposal changes an agreement or policy, a pull request holds the exact changes.
2. **Decide.** The proposal goes to a vote in the contract of the body that decides it.
3. **Execute.** A passed proposal is carried out.
4. **Evaluate.** People look at how it turned out, which can lead to new proposals.

A signal proposal in Community Governance asks what people think of an idea. It doesn't approve anything.

## The documents

The governance repository holds the [agreements](https://github.com/superbenefit/governance/blob/main/agreements/index.md) and [policies](https://github.com/superbenefit/governance/blob/main/policies/index.md). The [Repository Update Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/state/repository-update-policy.md) says how they are changed.
