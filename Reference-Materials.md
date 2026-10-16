# Reference Materials

The repository keeps its external research and design history in [`ref-docs/`](https://github.com/doublegate/RustyNES/tree/main/ref-docs). That tree is **immutable**: corrections are added as new dated supplemental files rather than edits. The primary hardware reference is the [NESdev wiki](https://www.nesdev.org/wiki/), and chip datasheets are in [`ref-docs/Datasheets/`](https://github.com/doublegate/RustyNES/tree/main/ref-docs/Datasheets).

These are background documents. The current behaviour of the emulator is specified in `docs/` (see [[Home]]), and much of the early design material below predates the current architecture.

## How references are used

Hardware behaviour is implemented from public documentation and pinned to public test ROMs. Other emulators are used as black-box oracles: their output may be run and compared, and their source is not read, with one named exception (the MIT-licensed TriCNES, under conditions set out in section 3a of the guardrails document). Where RustyNES code was nevertheless derived from another emulator, that derivation is recorded and the project is licensed accordingly; see [`docs/originality-and-provenance.md`](https://github.com/doublegate/RustyNES/blob/main/docs/originality-and-provenance.md), [`docs/provenance-failure-postmortem.md`](https://github.com/doublegate/RustyNES/blob/main/docs/provenance-failure-postmortem.md) and the rules in [`docs/ai-emulator-provenance-guardrails.md`](https://github.com/doublegate/RustyNES/blob/main/docs/ai-emulator-provenance-guardrails.md).

## Research reports

- [Research report](https://github.com/doublegate/RustyNES/blob/main/ref-docs/research-report.md): a synthesis of surveyed sources on the CPU, PPU, APU, mappers and scheduling models.
- [NESdev wiki technical report](https://github.com/doublegate/RustyNES/blob/main/ref-docs/nesdev-wiki-technical-report.md): hardware behaviour, cartridge formats, test ROMs and accuracy risks drawn from the NESdev wiki.
- [NES emulator comparison survey](https://github.com/doublegate/RustyNES/blob/main/ref-docs/Claude-NES_Emulator_Compare-Opus4.5.md): a feature and accuracy survey of existing emulators.
- [`Emulator_TechReports/`](https://github.com/doublegate/RustyNES/tree/main/ref-docs/Emulator_TechReports): survey reports on other NES emulators (Mesen2, ares/higan, puNES, FCEUX, TetaNES and several Rust projects).

## Design history

- [Architecture and technical design spec](https://github.com/doublegate/RustyNES/blob/main/ref-docs/RustyNES-Architecture-Design.md): the original design specification.
- [GUI framework change](https://github.com/doublegate/RustyNES/blob/main/ref-docs/RustyNES-GUI_Framework-Change.md): the evaluation that led to `winit` + `wgpu` + `egui` + `cpal`.
- [UI/UX design v1](https://github.com/doublegate/RustyNES/blob/main/ref-docs/RustyNES-UI_UX-Design-v1.md) and [v2](https://github.com/doublegate/RustyNES/blob/main/ref-docs/RustyNES-UI_UX-Design-v2.md): early interface designs.
- [Libretro core design](https://github.com/doublegate/RustyNES/blob/main/ref-docs/RustyNES-Libretro_Core.md): the original libretro plan; the current specification is in `docs/libretro/` ([[Libretro-Core]]).

## Dated supplements

Files named `YYYY-MM-DD-*.md` in `ref-docs/` are later additions, mostly reference material for the MiSTer FPGA work (framework, SDRAM and contribution requirements).
