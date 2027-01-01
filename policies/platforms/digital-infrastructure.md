---
title: Digital Infrastructure Policy
description: Where the official record is, what it is read from, and who looks after it
status: draft
---

## The daoURI

SuperBenefit DAO describes itself through a daoURI, the one web address that the [ERC-4824](https://eips.ethereum.org/EIPS/eip-4824) and [DAOIP-2](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-2.md) standards give a DAO for its public information. Its governance contract, `sb.dao.eth` on Ethereum (`0x652Bfd63FE50Ea2F6D0163a7FAF1E8f21C2870CD`), holds the address. It opens a [short document](https://governance.superbenefit.org/api/v1/dao) that links to every part of the official record, so people and software always start in the same place.

## The official record

What the daoURI leads to is SuperBenefit DAO's official record. The [governance site](https://governance.superbenefit.org) shows it as pages.

| Part of the record | Link in the daoURI document | Read from |
| --- | --- | --- |
| Who is in each governing body, and their voting power | `membersURI` | The contracts |
| Proposals and their results | `proposalsURI` | The contracts, and a saved copy of earlier Snapshot proposals |
| Votes and approvals | `activityLogURI` | The contracts, and the same saved copy |
| What each role is and how decisions are made | `governanceURI` | [GOVERNANCE.md](https://github.com/superbenefit/governance/blob/main/GOVERNANCE.md), and the settings in the contracts |
| The DAO's contracts, its treasury included, and what each is for | `contractsURI` | The governance contract, and the list on the legal page |
| Member cells, their accounts and their people | `cellsURI` | The Operational Governance contract, each cell's multisig, and the `cells` folder in the governance repository for names and descriptions |
| What each governing body can do, and its voting rules | `bodiesURI` | The contracts |
| Agreements and policies | `documentsURI` | The [governance repository](https://github.com/superbenefit/governance) |
| Legal documents, any series, the costs and where to pay them, and how to reach the Representative Agent | `legalURI` | The legal page in the governance repository |
| When the record was last updated | `statusURI` | The governance server |

The first five links are part of the standard. The others are SuperBenefit's own additions, except `legalURI`, which comes from a related draft standard, [DAOIP-9](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-9.md).

## What counts

The contracts on Ethereum count for who the members and delegates are, voting power, votes, approvals and balances. The governance repository counts for agreements, policies and the descriptions of cells. What the daoURI serves is a copy of these. If a copy is wrong, it is corrected.

## Changing what is behind a link

What is behind a link can move to another server or other software. This policy and the Operating Agreement don't change, as long as the link still leads to the same part of the record. SuperBenefit can add links for things the standard doesn't cover. It doesn't change what a standard link means.

## Online venues

SuperBenefit discusses governance on [Discord](https://discord.gg/DMezXT7UAt) and in [GitHub issues](https://github.com/superbenefit/governance/issues). It votes in [Aragon](https://app.aragon.org/dao/ethereum-mainnet/sb.dao.eth).

## Looking after it

The General Circle looks after the governance repository, the site, the server and the online venues. Everyone can read the official record for free.
