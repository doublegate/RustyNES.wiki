# Architecture Decision Records

RustyNES records cross-cutting decisions as Architecture Decision Records in Michael Nygard format (context, decision, consequences) in [`docs/adr/`](https://github.com/doublegate/RustyNES/tree/main/docs/adr). A superseded ADR is not rewritten; a newer ADR supersedes it and says so. The directory is the complete, current list (45 ADRs at v3.2.0); the selection below is a starting point.

## Core and timing

- [0001](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0001-mapper-dispatch.md): mapper dispatch through `Box<dyn Mapper>`.
- [0002](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0002-irq-timing-coordination.md): the IRQ-timing investigation that led to the master-clock rewrite.
- [0029](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0029-one-clock-every-cycle-timebase.md): the one-clock, every-cycle-bus-access timebase, the scheduler since v2.0.0 ([[Scheduler]]).
- [0033](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0033-cpu-2a03-revision-dma-frontier.md): the 2A03 die-revision DMA frontier.

## Formats and compatibility

- [0008](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0008-tas-movie-format.md): the `.rnm` movie format.
- [0028](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0028-v2-0-0-save-state-and-movie-format-break.md): the v2.0.0 save-state and movie format break.
- [0042](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0042-v3-removes-the-v2-7-5-deprecations-and-the-dead-nmi-edge-detector.md): API removals for v3.0.0 and the `LockstepBus` to `SystemBus` rename.
- [0043](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0043-v3-is-the-api-major-and-a-release-candidate-core.md): v3.0.0 as the API major with a release-candidate FPGA core; it supersedes [0041](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0041-hardware-release-is-v3.0.0.md).
- [0044](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0044-movies-and-netplay-carry-the-emulation-options.md) and [0045](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0045-a-core-timing-epoch-guards-movies-and-netplay.md): movies and netplay carry the emulation options and an emulation epoch.

## Mappers and data

- [0011](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0011-mapper-tiering.md): Core / Curated / BestEffort mapper tiers ([[Mapper-Ecosystem]]).
- [0031](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0031-game-db-must-not-override-mapper-controlled-state.md): the game database must never override mapper-controlled state.

## Platforms and features

- [0010](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0010-lua-scripting-engine.md), [0012](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0012-wasm-lua-piccolo-backend.md), [0016](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0016-host-mediated-script-ipc.md): Lua scripting ([[Scripting-Engine]]).
- [0024](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0024-mobile-bridge-and-hybrid-android-host.md), [0026](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0026-ios-host-and-shim.md): the shared mobile bridge and the iOS host ([[Mobile-and-Cross-Platform]]).

## Project policy

- [0035](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0035-rustynes-is-permanently-non-commercial.md): RustyNES is permanently non-commercial.
- [0036](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0036-relicense-gplv3-derivative-work.md): the relicense to GPL-3.0-or-later, because RustyNES is a derivative work of GPL emulators.
- [0037](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0037-mister-fpga-core-independent-hdl-implementation.md): the MiSTer FPGA core as an independent HDL implementation verified against RustyNES, with the reference firewall extended to HDL.
