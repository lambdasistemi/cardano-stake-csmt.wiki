# Logbook — June 2026

> **Week of Jun 15** — The repo launched from zero over the weekend: scaffold, CI, and
> the full indexing pipeline (ledger config, replay engine, snapshot extraction,
> per-epoch CSMT builder, history accumulator) were all merged by Sunday night.
> The foundation is solid enough to wire into a running daemon next week.

## Saturday 20th

### Scaffold + initial slices (PV)

- Merged [Scaffold cabal components, flake, CI, docs, speckit #12][12]
- Merged [Ledger config: ProtocolInfo + genesis ledger state #13][13]
- Merged [Replay engine: reapply blocks and detect epoch ticks #14][14]
- Merged [Snapshot extraction: ssStake credential stake and totalStake #15][15]

## Sunday 21st

### CSMT builder + rollback (PV)

- Merged [Per-epoch CSMT builder + reproducible epoch root + RocksDB columns #16][16]
- Merged [History accumulator: epoch roots to history root #17][17]
- Opened [Rollback: finalized checkpoint + replay-tail #18][18]

> **Week of Jun 22** — The daemon came alive: rollback, HTTP API, indexer engine, and
> release pipeline all merged on Monday, and by Tuesday the full proof path was
> verified end-to-end against a live devnet. Byron-era replay boundary bugs surfaced
> immediately and were fixed by Wednesday; Docker packaging is the remaining open item.

## Monday 22nd

### Daemon launch (PV)

- Merged [Rollback: finalized checkpoint + replay-tail #18][18]
- Merged [HTTP API + proofs #19][19]
- Merged [E2E golden: genesis epoch snapshot and roots #20][20]
- Merged [Release pipeline + architecture/API docs #21][21]
- Merged [ci: mint release token from org GitHub App instead of deploy key #22][22]
- Merged [feat: add daemon runtime config #28][28]
- Merged [Indexer engine: replay from genesis and write epoch roots #30][30]
- Opened [Daemon wiring: run indexer and HTTP over live stores #31][31]

## Tuesday 23rd

### Live daemon E2E + Byron fixes (PV)

- Merged [Daemon wiring: run indexer and HTTP over live stores #31][31]
- Merged [Live HTTP E2E: deployed daemon proof path #32][32]
- Merged [Indexer: skip Byron-era epoch boundaries #34][34]

## Wednesday 24th

### Byron replay fix + Docker (PV)

- Merged [Fix Byron replay epoch PastHorizon #36][36]
- Opened [chore: add docker image for deployment #37][37]

[12]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/12
[13]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/13
[14]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/14
[15]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/15
[16]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/16
[17]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/17
[18]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/18
[19]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/19
[20]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/20
[21]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/21
[22]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/22
[28]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/28
[30]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/30
[31]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/31
[32]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/32
[34]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/34
[36]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/36
[37]: https://github.com/lambdasistemi/cardano-stake-csmt/pull/37
