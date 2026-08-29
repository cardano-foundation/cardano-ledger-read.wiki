# Logbook — August 2026

> **Week of Monday 24th** — Moves the pin set from cardano-node 11.0.1 to
> 11.1.0, absorbing two upstream majors (`ouroboros-consensus` 4.1,
> `cardano-crypto-class` 2.5) as source-only renames plus one new pinned
> assertion on VRF key size, unblocking `cardano-wallet`'s epic #5395. Follows
> immediately with `upgradeToOutputDijkstra`, closing a silent gap in the
> era-upgrade ladder that no grep-based census could have surfaced. Closes the
> week adding `CONTRIBUTING.md`, prompted by a contributor (#20) losing five
> days to an undocumented zero-tolerance hlint gate and fork-CI approval
> quirks.

## Tuesday 25th

### Node 11.1.0 pin bump (PV)

Issue: [#21][i21]

- Merged [chore: move pin set from cardano-node 11.0.1 to 11.1.0 #22][22] —
  source-only adaptation to two upstream majors (renamed modules, relocated
  Praos header types, `IsPhase2Valid` rename) plus one new pinned assertion on
  VRF sign-key size

### Era-upgrade ladder (PV)

Issue: [#23][i23]

- Merged [feat: add upgradeToOutputDijkstra #24][24] — adds the previously
  missing Dijkstra rung to the `Output` era-upgrade ladder

### Documentation (PV)

- Merged [docs: add CONTRIBUTING.md #25][25] — documents the required
  `just ci` pre-PR check, zero-tolerance hlint, and fork-PR approval gating

[22]: https://github.com/cardano-foundation/cardano-ledger-read/pull/22
[i21]: https://github.com/cardano-foundation/cardano-ledger-read/issues/21
[24]: https://github.com/cardano-foundation/cardano-ledger-read/pull/24
[i23]: https://github.com/cardano-foundation/cardano-ledger-read/issues/23
[25]: https://github.com/cardano-foundation/cardano-ledger-read/pull/25
