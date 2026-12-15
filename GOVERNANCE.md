---
title: SuperBenefit governance
description: Who governs SuperBenefit, what membership means, and how proposals are made and decided
---

This is SuperBenefit's governance document. It explains who makes decisions, what membership means in each part of SuperBenefit, and how proposals are discussed, decided and recorded. Under the [DAOIP-2 standard](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-2.md), SuperBenefit DAO's daoURI document gives this file as its `governanceURI`, so tools that read the DAO's record can show it.

SuperBenefit is a purpose-aligned network of small, autonomous teams using emerging technologies for systems transformation. SuperBenefit DAO is its operational body: SuperBenefit DAO LLC, a non-profit Marshall Islands DAO LLC set up by its [Operating Agreement](https://github.com/superbenefit/governance/blob/main/agreements/dao/operating-agreement.md). SuperBenefit and SuperBenefit DAO are not the same thing. The community decides cultural and social matters, and the DAO decides business operations.

## The DAO on chain

SuperBenefit's on-chain governance runs on one Aragon OSx DAO on Ethereum mainnet, `sb.dao.eth`, at address `0x652Bfd63FE50Ea2F6D0163a7FAF1E8f21C2870CD`. Each governance body is a plugin installed on that DAO, and its contract decides what the body can do. The [Voting Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/voting-policy.md) records the rules set in those contracts. Where the policy and the contracts differ, the contracts decide what happens on chain, and the policy is updated to match.

| Body | Who it is | How it decides |
| --- | --- | --- |
| Community Governance | The SuperBenefit community, voting with delegated $SPRB | A vote of delegated $SPRB. Proposers need 10,000 $SPRB of voting power. Voting lasts at least 14 days, more than 50% of yes and no votes must be yes, and votes cast must reach 10% of the $SPRB supply. For now its proposals can only change the DAO's metadata. |
| Operational Governance | SuperBenefit DAO's members, which are its Cells | A multisig where 2 of its 2 signers must approve. |
| General Circle | 5 to 6 active participants who coordinate across SuperBenefit's bodies | A multisig where 3 of its 6 signers must approve. |
| Admin | Two admin addresses | Each admin can execute an action alone, with no vote. |

Anyone can execute a proposal that has passed in Community Governance, Operational Governance or the General Circle.

The governance server publishes the DAO's current members, proposals, votes, bodies and permissions, starting from <https://governance.superbenefit.org/api/v1/dao>. The [governance site](https://governance.superbenefit.org) shows the same records as web pages.

## Membership

**SuperBenefit Community.** Everyone who takes part in SuperBenefit's spaces is part of the community, and the [Community Agreements](https://github.com/superbenefit/governance/blob/main/agreements/community/index.md) and the [Code of Conduct](https://github.com/superbenefit/governance/blob/main/CODE_OF_CONDUCT.md) apply to them all. Community Governance votes with $SPRB, which stands for reputation and governance rights in SuperBenefit, not ownership or an economic interest. $SPRB counts toward a vote only once it is delegated, either to the holder's own address or to someone they trust to vote for them. Voting power on a proposal is fixed when the proposal is created.

**SuperBenefit DAO.** Under the Operating Agreement, the DAO's members are Cells: autonomous teams that carry out SuperBenefit's purpose, each identified by a permissioned multisig wallet. Only Cells vote in the DAO's governance. Individuals take part as Contributors through a Cell, and the [Contributor Eligibility Policy](https://github.com/superbenefit/governance/blob/main/policies/operations/contributor-eligibility.md) sets out what that takes. Contributors also take part directly in community governance.

**General Circle.** The [General Circle Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/general-circle-policy.md) sets out how the Circle works. Its members are volunteers chosen by its existing members. It acts only within the authority the community and the DAO delegate to it, and it is the default delegate for operational matters that are not delegated elsewhere or kept for the Cells to decide.

## How proposals work

Every proposal goes through four phases: propose, decide, execute and evaluate. The [Proposal Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/proposal-policy.md) sets the common standards, and each body keeps its own rules for who may submit to it.

1. **Draft and discuss.** A draft proposal starts as an issue in the [governance repository](https://github.com/superbenefit/governance/issues/new/choose), using the template for a proposal, a policy update or an agreement update. SuperBenefit discusses governance in that issue and on [SuperBenefit's Discord](https://discord.gg/DMezXT7UAt). When the discussion moves forward on Discord, someone adds what was said or decided there as a comment on the issue, with a link, so the issue holds the whole record.
2. **Write it up by type.** Every proposal uses one of the [DAOIP-4](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-4.md) proposal types: treasury, protocol or metagovernance. Each category has a [template](https://github.com/superbenefit/governance/tree/main/proposals/templates). Its first line, `Proposal type:`, stays at the top of the proposal so the type is recorded with it.
3. **Change the documents alongside it.** A proposal that changes an agreement or policy comes with a pull request to the governance repository holding the exact changes. The pull request is merged only once the proposal is approved.
4. **Decide.** The proposal goes to the body with authority over the matter and is decided under that body's rules: on chain for major changes, or through the off-chain process the body's agreements set for minor ones. Proposals that affect shared resources, such as the ENS token, Top Hat administration or the community treasury, are coordinated between the bodies they affect.
5. **Execute and record.** A passed proposal is carried out, and every proposal's outcome is recorded, whether it passed or not. The governance server reads every on-chain proposal and vote, along with SuperBenefit's earlier Snapshot proposals.
6. **Evaluate.** Outcomes are reviewed against what the proposal set out to do, which can lead to new proposals.

## Changing agreements and policies

The [Amendment Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/amendment-policy.md) separates major changes from minor ones. Major changes, including any change to the Operating Agreement, go through on-chain governance in the contract of the body that owns them. Minor changes inside a policy domain follow that domain's own process. Community agreements change only through community governance, and the DAO's agreements only through operational governance. A change that affects the relationship between the community and the DAO, or SuperBenefit's basic structure, needs the approval of the bodies it affects.

Some rights cannot be amended away: Members' voting rights, SuperBenefit DAO's non-profit status, and its governance by more than one group of stakeholders.

The [governance repository](https://github.com/superbenefit/governance) keeps the agreements and policies. The [governance site](https://governance.superbenefit.org/proposals/) is the official record of decided proposals. The [Repository Update Policy](https://github.com/superbenefit/governance/blob/main/policies/metagovernance/state/repository-update-policy.md) says which changes need a governance decision and which maintainers can make directly, such as fixing a typo or a broken link.
