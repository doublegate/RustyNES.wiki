# APU and Mixer: the 2A03 audio unit

**Specification:** [`docs/apu-2a03.md`](https://github.com/doublegate/RustyNES/blob/main/docs/apu-2a03.md). **Crate:** `crates/rustynes-apu`. **Expansion audio:** [`docs/expansion-audio.md`](https://github.com/doublegate/RustyNES/blob/main/docs/expansion-audio.md). **Where the audio models come from:** [`docs/audio-provenance.md`](https://github.com/doublegate/RustyNES/blob/main/docs/audio-provenance.md).

The APU has five channels (two pulses, triangle, noise and the DMC sample channel) and a frame counter in 4-step or 5-step mode that clocks envelopes, sweeps and length counters. RustyNES clocks it from the same master clock as the CPU and PPU, so the frame-counter IRQ, `$4015` reads and DMC DMA land on the exact CPU cycle.

## Signal path

1. **Channels.** Each channel's output is an integer level updated on the cycle it changes.
2. **Non-linear mixer.** The channels are combined through lookup tables that model the 2A03's non-linear DAC, rather than a linear sum.
3. **Band-limited synthesis.** Level changes are registered at CPU-cycle resolution and resampled to the host rate (typically 44.1 or 48 kHz) with a band-limited step synthesizer, which avoids the aliasing of naive decimation.
4. **Analog filter chain.** The default models the NES front-loader output (two high-pass stages and a low-pass); softer Famicom and "clean" models are selectable. The filter choice is tonal only and is not part of the save state.

## DMC and DMA

The APU has no bus of its own. When the DMC needs a sample byte, the bus performs the fetch inside the CPU's unified DMA and hands the byte back, so the CPU stalls and the side effects of re-read registers happen as on hardware. Load and reload DMAs are distinct, because they start on different get/put phases. See [[Scheduler]].

## Expansion audio

Mapper-side synthesizers mix into the same output: VRC6, VRC7 (FM), MMC5, Namco 163, Sunsoft 5B and the Famicom Disk System's 2C33 wavetable. The NSF / NSFe player drives the real APU and these synthesizers.

## How it is checked

blargg's APU suites for NTSC and PAL, the `apu_test` frame-counter probes, the APU and DMA sections of AccuracyCoin, and audio hashes in the commercial-ROM oracle. Current results are in [`docs/STATUS.md`](https://github.com/doublegate/RustyNES/blob/main/docs/STATUS.md#test-roms).
