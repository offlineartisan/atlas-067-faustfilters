# atlas-067-faustfilters

**Ladder sweep** · Sweep six filter designs and nine outputs.

![Atlas 067 Ladder sweep CLAP editor with Cutoff, Resonance, Heat and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [SpotlightKid/faustfilters](https://github.com/SpotlightKid/faustfilters) (ISC) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Virtual-analog filter collection (DPF + Faust)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-067-faustfilters/releases) page:

- **Linux (`x86_64`)**: `atlas-067-faustfilters-linux-x86_64.clap.tar.gz` — extract `atlas-067-faustfilters.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-067-faustfilters-macos-arm64.clap.tar.gz` — extract `atlas-067-faustfilters.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=67 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_067_faustfilters.so` to `atlas-067-faustfilters.clap`.
On macOS, package `target/release/libatlas_067_faustfilters.dylib` into `atlas-067-faustfilters.clap/Contents/MacOS/atlas-067-faustfilters`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
