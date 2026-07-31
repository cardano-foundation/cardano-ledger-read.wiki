# Logbook — June 2026

> **Week of Monday 8th** — Documentation catch-up: audits `docs/index.md` and
> `docs/api.md` against the actual source and fixes several drifted claims (a
> non-existent `getEraBlock` import, a mislabeled `EraValue` GADT that's actually an
> existential, a Byron-to-Conway era list missing Dijkstra), rewrites the README to
> the org's standard structure, and adds an `architecture.md` page plus an agent
> layer (`AGENTS.md` + a Claude skill) so an assistant landing in the repo has a
> verified map of the code. Docs-only — no code, tests, or workflows touched.

## Friday 12th

### Documentation alignment (PV)

- Merged [docs: align documentation with code and add agent layer #18][18] — fixed a
  non-compiling `docs/index.md` example, corrected `EraValue`'s existential (not
  GADT) representation, added the missing Dijkstra era to README/docs era lists,
  added `architecture.md`, and added `AGENTS.md` + a repo skill

> **Week of Monday 22nd** — Moves CI onto the Cardano Foundation's self-hosted
> `nix-enabled-runners` fleet in place of GitHub-hosted `ubuntu-latest`, keeping the
> same `setup-nix` + Cachix flow for the no-docker library build; docs and release
> workflows stay on `ubuntu-latest` pending a follow-up.

## Friday 26th

### CI runners migration (PV)

- Merged [ci: migrate to nix-enabled-runners #19][19]

[18]: https://github.com/cardano-foundation/cardano-ledger-read/pull/18
[19]: https://github.com/cardano-foundation/cardano-ledger-read/pull/19
