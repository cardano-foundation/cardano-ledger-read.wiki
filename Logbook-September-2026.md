# Logbook — September 2026

> **Week of Monday 14th** — Two threads. The pin set moves to cardano-node 11.1.1, and a contributor's change that retains the exact CBOR bytes of transaction outputs (needed by `cardano-wallet` for dApp transaction review) is brought to merge by making its output-bytes decoding era-polymorphic and covering it with era-by-era tests.

## Tuesday 15th

### Exact output bytes across eras (PV)

Worked on the contributor branch that keeps the source bytes of each output in a Conway-valid transaction. Output-bytes decoding was made era-polymorphic instead of per-era, tests now assert that the spans come from the source bytes and ratchet the era ladder, and the noncanonical-encoding property is covered at every era and at the era boundary. A cross-era assertion that could not hold on this branch was dropped. The dependency pin set was also advanced to cardano-node 11.1.1.

## Wednesday 16th

### Output spans merged (PV)

[feat(tx): retain exact output CBOR from Conway-valid transactions #20][20] merged after the branch was brought up to date with main.

[20]: https://github.com/cardano-foundation/cardano-ledger-read/pull/20
