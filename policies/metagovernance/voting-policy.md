---
title: Voting Policy
description: How SuperBenefit's governance bodies vote, and how delegated $SPRB votes work
---

This policy describes how SuperBenefit's governance bodies vote. Each body's rules are set in its smart contracts on the SuperBenefit DAO (`sb.dao.eth`, Aragon OSx on Ethereum mainnet), and this policy records them. If this policy and the contracts differ, the contracts decide what happens on-chain, and this policy should be updated to match.

## Governance Bodies

| Body | How it decides |
| --- | --- |
| Admin | Each admin can execute an action alone. |
| General Circle | Multisig: 3 of its 6 members must approve. |
| Operational Governance | Multisig: 2 of its 2 members must approve. |
| Community Governance | A vote of delegated $SPRB, described below. |

## Voting Power

In Community Governance, voting power is the number of $SPRB votes delegated to an address, not the number of tokens it holds. A member's voting power on a proposal is fixed at the proposal's snapshot, taken when the proposal is created. Tokens bought, sold or delegated after that point don't change the votes on that proposal.

The $SPRB token represents reputation and governance rights within SuperBenefit, not ownership or economic interest. Token distribution and eligibility are set out in the Contributor Eligibility Policy.

## Delegation

$SPRB counts toward a vote only once it is delegated. Holders delegate to themselves to vote directly, or to another address they trust to vote for them. Delegation can be changed at any time, and a change applies to proposals created after it. Delegated votes are public on-chain.

To delegate, open the [Members page in the Aragon app](https://app.aragon.org/dao/ethereum-mainnet/sb.dao.eth/members), select Community Governance and use the Delegation form.

## Community Governance Rules

- **Creating a proposal:** the proposer needs at least 10,000 $SPRB of voting power.
- **Voting period:** at least 14 days.
- **Support:** a proposal passes only if more than 50% of the yes and no votes are yes.
- **Participation:** votes cast, including abstentions, must reach at least 10% of the $SPRB supply at the proposal's snapshot.
- **Changing a vote:** voters can change their vote while the proposal is open. Because of this, a proposal can't be executed early and is decided when the voting period ends.
- **Execution:** anyone can execute a proposal that passed.

At present, Community Governance proposals can only change the DAO's metadata.

## Governance Body Autonomy

Each governance body maintains its own governance processes encoded in smart contracts, and may change its own rules through those processes. When it does, this policy is updated to match.

When decisions affect shared resources such as the ENS token, Top Hat administration, or community treasury, the relevant governance bodies coordinate to ensure appropriate stakeholder participation while respecting each body's established processes.

## Transparency

Every proposal, vote and outcome is recorded on-chain. SuperBenefit publishes them, together with its earlier Snapshot proposals, through its Governance API and governance site, so that decisions stay open to review and past decisions can inform future ones.
