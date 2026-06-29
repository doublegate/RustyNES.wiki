# Reference Materials

The RustyNES project was heavily influenced by a wealth of external research, hardware documentation, and architectural surveys of other cycle-accurate emulators. While the main wiki pages cover the living implementation specifications of RustyNES, this page indexes the historical design documents and external references that paved the way for v1.0.0.

All of these documents are preserved in the main repository's [`ref-docs/` directory](https://github.com/doublegate/RustyNES/tree/master/ref-docs) as immutable historical context.

## Design-History Specifications

These documents outline the original aspirational design of RustyNES. They have been retained to preserve the decision-making process, though the architecture may have evolved since they were written:

- **[Architecture & Technical Design Spec](https://github.com/doublegate/RustyNES/blob/master/ref-docs/RustyNES-Architecture-Design.md)**: The original comprehensive design spec covering vision, crate structure, pipelines, and the reference matrix.
- **[GUI Framework Change](https://github.com/doublegate/RustyNES/blob/master/ref-docs/RustyNES-GUI_Framework-Change.md)**: An evaluation memo comparing frameworks like Iced, WGPU, egui, SDL2, and Dioxus before standardizing on `winit` + `wgpu` + `egui` + `cpal`.
- **[UI/UX Design v1](https://github.com/doublegate/RustyNES/blob/master/ref-docs/RustyNES-UI_UX-Design-v1.md)**: Original UI/UX Phase 1 MVP design covering the "Nostalgic Futurism" theme.
- **[UI/UX Design v2](https://github.com/doublegate/RustyNES/blob/master/ref-docs/RustyNES-UI_UX-Design-v2.md)**: Aspirational design covering run-ahead, CRT pipelines, HTPC 10-foot modes, and HD packs.

## Research & External Knowledge

These are deep research reports generated during the project's inception. They represent a snapshot of external knowledge on NES emulation and hardware behavior:

- **[Research Report](https://github.com/doublegate/RustyNES/blob/master/ref-docs/research-report.md)**: A deep synthesis of over 60 surveyed sources on CPU/PPU/APU hardware, mappers, lockstep models, and the state-of-the-art in emulation.
- **[Nesdev Wiki Technical Report](https://github.com/doublegate/RustyNES/blob/master/ref-docs/nesdev-wiki-technical-report.md)**: A distillation of hardware behavior, cartridge formats, test ROMs, and accuracy risks drawn directly from the canonical Nesdev community wiki.
- **[NES Emulator Comparison Survey](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Claude-NES_Emulator_Compare-Opus4.5.md)**: Accuracy benchmarks and feature matrices comparing leading NES emulators to guide the Rust implementation.

## Per-Emulator Technical Reports

The `ref-docs/Emulator_TechReports/` directory contains deep dives into notable NES emulators to survey architecture, accuracy approaches, mapper coverage, and reusable patterns:

- **[Mesen2](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/Mesen2-Technical-Report.md)**: The 100%-accuracy gold-standard reference.
- **[Ares/Higan](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/Ares-Technical-Report.md)**: Reference for lockstep PPU-dot scheduling.
- **[puNES](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/puNES-Technical-Report.md)**: Broad mapper coverage and second-reference accuracy.
- **[FCEUX](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/FCEUX-Technical-Report.md)**: TAS-tooling and debugging model reference.
- **[TetaNES](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/TetaNES-Technical-Report.md)**: Pure-Rust architecture reference.
- **Other Rust Implementations**: [Rustico](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/Rustico-Technical-Report.md), [Pinky](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/Pinky-Technical-Report.md), [rib](https://github.com/doublegate/RustyNES/blob/master/ref-docs/Emulator_TechReports/rib-nes-emulator-Technical-Report.md), and others.

---

*(Note: For the most up-to-date, code-synced documentation for RustyNES, refer to the other pages on this Wiki which summarize the `docs/` tree).*
