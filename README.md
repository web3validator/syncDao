# SyncDAO

Modular DAO governance for the Canton Network — built natively on Daml.

Create DAOs, submit proposals, vote, manage treasuries. With Canton's privacy model, governance stays between participants, not broadcast to the world.

Designed for regulated environments. Inspired by [DAO DAO](https://daodao.zone) from the Cosmos ecosystem.

---

## The problem

Canton Network is built for institutions. But right now, participants — validators, app providers, small firms — have no native way to coordinate governance on-chain. Proposals, votes, and treasury decisions happen off-chain or are locked inside the DSO process with no tooling around them.

## What SyncDAO does

Composable governance tooling for Canton:

- **Token-weighted voting** — vote with Canton Coin holdings or delegated weight
- **Multisig** — M-of-N approval flows for treasuries and operations
- **SubDAOs** — nested governance for working groups, committees, departments
- **Proposal lifecycle** — create → vote → execute/reject, all on-ledger with full audit trail
- **Privacy by default** — proposals and votes visible only to DAO members, not the entire network

## Who it's for

| Who | What |
|-----|------|
| Validator operators | Coordinate upgrades, vote on parameter changes, manage shared budgets |
| App providers | Govern feature roadmaps, allocate development funds |
| Small firms / projects | Transparent decisions with auditable history — no custom governance needed |
| DSO participants | Better proposal tracking, vote visualization, delegation |

## How it works

Every SyncDAO instance is composed of three parts (same pattern as DAO DAO):

**Core** — treasury, member registry, execution of approved proposals

**Voting module** (pluggable) — determines who can vote and with what weight:
- Token-weighted (Canton Coin)
- Multisig (M-of-N)
- One-member-one-vote

**Proposal module** (pluggable) — defines how proposals are created, voted on, and resolved

Modules are interchangeable. A token-weighted voting module works with any proposal module, and vice versa.

### Why Canton is a better fit than public chains

On public blockchains, all votes are globally visible. Canton's sub-transaction privacy changes this:

- **Proposal visibility** scoped to DAO members only
- **Vote privacy** configurable per DAO — public or restricted
- **Treasury operations** visible only to signatories

This makes DAO governance practical for institutions where transparency is needed *within* an organization but not to the outside world.

### Daml-native

Built directly on Daml — no bridge layers, no wrapped contracts. Proposals and votes are Daml contracts on the Canton ledger, executed through the Ledger API:

- Full compatibility with existing Canton infrastructure
- Works with any validator's participant node
- Planned integration with Cantara for app distribution and subscription billing
- Planned support for Featured App Activity Markers (network rewards)

## Roadmap

| Phase | What | Status |
|-------|------|--------|
| 0 | Concept, architecture, Daml model design | **current** |
| 1 | Core + token-weighted voting + basic proposals on DevNet | Q2 2026 |
| 2 | Multisig, SubDAOs, treasury management | Q3 2026 |
| 3 | UI + REST API + TestNet deployment | Q3 2026 |
| 4 | MainNet, Cantara integration | Q4 2026 |

## Background

Our team contributed to building [DAO DAO](https://github.com/DA0-DA0) — the leading governance platform in the Cosmos ecosystem, used by hundreds of DAOs across multiple chains. We're bringing those patterns to Canton, where privacy and compliance features make governance tooling even more valuable.

## Status

**Phase 0 — concept and design.** This repo contains the architectural vision and planned Daml models. Implementation begins after our [Canton Validator Toolkit](https://github.com/web3validator/canton-validator-toolkit) stabilizes.

---

## Links

- [Canton Network](https://docs.sync.global/)
- [DAO DAO](https://github.com/DA0-DA0) — our prior work and inspiration
- [Canton Validator Toolkit](https://github.com/web3validator/canton-validator-toolkit)
- [Daml docs](https://docs.daml.com/)

---

Built by [web34ever](https://web34ever.com)