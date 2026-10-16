# Netplay and Rollback

**Specification:** [`docs/netplay-webrtc.md`](https://github.com/doublegate/RustyNES/blob/main/docs/netplay-webrtc.md). **Crate:** `crates/rustynes-netplay`. **Deployable signaling bundle:** [`deploy/`](https://github.com/doublegate/RustyNES/tree/main/deploy).

RustyNES has GGPO-style rollback netplay for two to four players, over UDP on native builds and WebRTC data channels in the browser, with room codes, STUN/TURN NAT traversal and spectators.

## How rollback works

Rollback depends on the core's determinism contract: the same state and inputs always produce the same next frame. Each peer runs ahead on predicted remote input. When a remote input arrives that differs from the prediction, the session restores a snapshot from the last confirmed frame and re-simulates up to the present. The rollback session is transport-agnostic: it sends and polls messages, and UDP or WebRTC carries them.

## Peers must be running the same machine

A session is refused, with its reason, unless the peers match on:

- the ROM;
- the emulation options that change what the console computes (console model, chip revisions, power-on state, overclock, sprite limit and the rest; [ADR 0044](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0044-movies-and-netplay-carry-the-emulation-options.md));
- the emulation epoch, which rises whenever a release changes emulated output ([ADR 0045](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0045-a-core-timing-epoch-guards-movies-and-netplay.md)).

The wire protocol is versioned. At v3.2.0 it is protocol 8, which added batched input retransmission; a peer on an older protocol is refused as another emulator version rather than left to time out. Peers on releases before v3.0.0 cannot give that reason and may simply time out.

## Related

Run-ahead uses the same snapshot and restore machinery but is disabled during netplay ([[Frontend-Architecture]]). The specification records which parts of the browser path have been verified in live sessions and which have not.
