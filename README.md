# Talkie

> **Archived in December 2026.** I've stopped working on Talkie and this repository is read-only.
> The code and the last releases are still here if you want to use them or fork it.

**The modern notepad.**

Set up one shortcut to immediately transcribe notes to a markdown file. It can be combined with an Openclaw instance to immediately speak to an agent, or used with Obsidian as a voice notes platform.

![Talkie's editor, newest capture first](docs/editor.png)

## Stable and Nightly

Talkie comes in two channels, installable side by side:

- **Talkie** — the stable release.
  [Download Talkie.dmg](https://github.com/haakon-kohler/Talkie/releases/latest/download/Talkie.dmg).
- **Talkie Nightly** — the newest features first, with the inverted icon.
  Published from the `nightly` branch on every change.
  [Download Talkie-Nightly.dmg](https://github.com/haakon-kohler/Talkie/releases/download/nightly-latest/Talkie-Nightly.dmg).
  Only the newest nightly is kept; for an earlier one, build that commit
  from source (see [Running it](#running-it)).

Both links always point at the newest build of their channel. The builds are
for Apple silicon only, on macOS 13 or later. There is no Intel build; on an
Intel Mac, build Talkie from source.

Each keeps its own settings, model and permissions. Both write to
`~/Documents/Talkie/talkie.md` unless told otherwise, so give them different
shortcuts if you run both at once.

## Running it

Requires [Rust](https://rustup.rs/) (via rustup) and
[Trunk](https://trunkrs.dev/) (`cargo install trunk`). No node, no npm.

```sh
cargo tauri dev
```

`cargo tauri build` produces the `.app`/`.dmg`. Add
`--config src-tauri/tauri.nightly.conf.json` to either command for Talkie
Nightly.

## From a terminal

The capture pipeline also runs without the app, for scripts and for testing
hooks or whatever watches the file. The speech model has to be installed
first — open Talkie once.

```sh
Talkie transcribe <file.wav>                      # print the transcript
Talkie capture --wav <file.wav> [--note <path>]   # transcribe, then add it as a capture
Talkie capture --text <text> [--note <path>]      # add text as if it were a capture
```

`Talkie` is `/Applications/Talkie.app/Contents/MacOS/talkie`, or
`"/Applications/Talkie Nightly.app/Contents/MacOS/talkie"`, which uses
Nightly's model, hooks and notes file. A capture runs the `on-capture` and
`after-capture` hooks and lands in the notes file from settings unless
`--note` names another. Stdout carries only the transcript or
what was written; the exit code is 0 on success, 1 on failure and 2 on a
malformed command.


# About

## Inspiration

Based on [Handy](https://github.com/cjpais/handy), a great FOSS app for voice transcription.

## Architecture

Rust end to end: [Tauri 2](https://tauri.app) hosting a
[Leptos](https://leptos.dev) CSR frontend compiled to WASM by Trunk. The one
piece of JavaScript is a frozen [CodeMirror 6](https://codemirror.net) bundle
behind a typed wasm-bindgen wrapper — see `ui/assets/vendor/README.md`.

Speech recognition uses Parakeet V3 through
[transcribe-rs](https://crates.io/crates/transcribe-rs); the audio capture,
resampling, and VAD code is ported from Handy (MIT) with its notice retained.

## License

PolyForm Noncommercial 1.0.0 — see `LICENSE`. The ported Handy audio code remains MIT.

The speech model Talkie downloads on first run is NVIDIA's
[Parakeet TDT 0.6B V3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3),
CC-BY-4.0, in the int8 ONNX export Handy distributes. Talkie mirrors that
archive unchanged on the
[`model-parakeet-v3-int8`](https://github.com/haakon-kohler/Talkie/releases/tag/model-parakeet-v3-int8)
release.
