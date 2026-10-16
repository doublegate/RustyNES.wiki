# Mobile and Cross-Platform

**Specifications:** [`docs/android.md`](https://github.com/doublegate/RustyNES/blob/main/docs/android.md), [`docs/ios.md`](https://github.com/doublegate/RustyNES/blob/main/docs/ios.md). **Decisions:** [ADR 0024](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0024-mobile-bridge-and-hybrid-android-host.md) (the shared bridge), [ADR 0026](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0026-ios-host-and-shim.md) (the iOS host), [ADR 0035](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0035-rustynes-is-permanently-non-commercial.md) (no monetization).

Every platform runs the same core. A port adds a new host around it and never changes the chip crates or what they emit.

## Platforms at v3.2.0

The README's [platform table](https://github.com/doublegate/RustyNES/blob/main/README.md#platforms) is the current reference. In summary:

| Platform | How it is distributed |
| --- | --- |
| Linux, Windows, macOS (Apple silicon) | Release binaries; other desktop targets build from source |
| Browser (WebAssembly) | [Hosted build](https://doublegate.github.io/RustyNES/), also buildable locally |
| Android | APKs on GitHub Releases (sideload) |
| iOS / iPadOS | TestFlight |
| RetroArch | The libretro core ([[Libretro-Core]]) |

A GPU with a `wgpu` backend is required: Vulkan, Metal, DX12, or WebGPU / WebGL2 in the browser.

## The mobile architecture

- **`rustynes-mobile`** is the shared bridge: a typed control surface over the core from which UniFFI generates both the Kotlin and the Swift bindings.
- **`rustynes-android`** adds the JNI/NDK glue UniFFI cannot express (the surface and the audio sink) under a Jetpack Compose app in `android/`.
- **`rustynes-ios`** adds the Metal surface and CoreAudio glue under a SwiftUI app in `ios/`.

Both apps render through `wgpu` with the shared shader stack, and save states use the same platform-independent format as the desktop. No ROMs are bundled.

## Store listings

RustyNES is permanently non-commercial (ADR 0035). No app-store launch has happened; a free store listing, with no ads, tracking or paid unlock, may follow after the mobile apps are run on real devices as part of the v3.x hardware-verification plan ([`to-dos/plans/v3.x-hardware-verification-plan.md`](https://github.com/doublegate/RustyNES/blob/main/to-dos/plans/v3.x-hardware-verification-plan.md)). That is a plan, not a release.
