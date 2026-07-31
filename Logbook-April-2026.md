# Logbook — April 2026

## Thursday 2nd

### CI maintenance (PV)

- Opened [Update GitHub Actions to Node.js 24 #10][10]

## Friday 3rd

### CI maintenance (PV)

- Merged [Update GitHub Actions to Node.js 24 #10][10]

## Wednesday 15th

### Node 10.7.0 (PV)

Bumped dependency versions for cardano-node 10.7.0, adapted the source to
cardano-ledger-core 1.19 API changes, and updated the flake/nix to match
[#12][12].

## Thursday 16th

### 10.7.1 (PV)

Quick follow-up: bumped to 10.7.1.

> **Week of Monday 20th** — Bootstraps Spec-Driven Development tooling, bringing the
> upstream tier of the three-repo stack in line with the spec-driven workflow already
> used downstream in cardano-wallet and cardano-balance-transaction. Ratifies a project
> constitution grounded in the actual code shape — closed-world era dispatch via type
> families and GADT pattern matching over `KnownEras`, rather than open typeclasses —
> encoding rules directly relevant to the open Dijkstra issues (#7, #8, #9). Opened and
> merged same day.

## Wednesday 22nd

### Speckit bootstrap (PV)

- Merged [chore: bootstrap speckit and add project constitution v1.0.0 #15][15]

[10]: https://github.com/cardano-foundation/cardano-ledger-read/pull/10
[12]: https://github.com/cardano-foundation/cardano-ledger-read/pull/12
[15]: https://github.com/cardano-foundation/cardano-ledger-read/pull/15
