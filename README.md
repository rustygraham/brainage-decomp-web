# Brain Age Decomp — Web (Single-Player BYOR)

Clean-room, **100% client-side, zero-backend** Bring-Your-Own-ROM (BYOR) WebAssembly port of *Brain Age: Train Your Brain in Minutes a Day!* (Nintendo DS, USA Rev 1, Game Code `ANDE`), built on top of [`brainage-decomp`](https://github.com/rustygraham/brainage-decomp).

> **Looking for the hosted playable version with Online Multiplayer?** Play it via [**`brainage-decomp-multiplayer`**](https://github.com/rustygraham/brainage-decomp-multiplayer) ([GitHub Pages](https://rustygraham.github.io/brainage-decomp-multiplayer/)). This repository is preserved as the standalone offline single-player port for anyone who wants a self-contained browser build with zero server infrastructure.

## Related Repositories

| Repository | Description |
| :--- | :--- |
| [**`brainage-decomp`**](https://github.com/rustygraham/brainage-decomp) | 100% bit-for-bit matching ARM9 + ARM7 Nintendo DS decompilation |
| [**`brainage-decomp-web`**](https://github.com/rustygraham/brainage-decomp-web) *(this repo)* | Standalone 100% offline, zero-backend BYOR WebAssembly port |
| [**`brainage-decomp-multiplayer`**](https://github.com/rustygraham/brainage-decomp-multiplayer) | Hosted BYOR WebAssembly port with 2–16 player online Calculation Battle |

## Clean-Room & Privacy Policy

- **Zero copyrighted assets included:** This repository contains **no** retail ROMs, BIOS dumps, audio/font/graphics data, or extracted NitroFS files. Every tracked file is pure text source code, build tooling, or hash metadata.
- **100% client-side in your browser:** Supply your own legally dumped `.nds` backup (`Brain Age (USA) (Rev 1)`, game code `ANDE`). Verification, NitroFS mounting, emulation, and 256 KiB SRAM saves run entirely locally inside your browser (IndexedDB + WebAssembly) with zero uploads and zero external network dependencies.

## Self-Host on GitHub Pages (2 Steps)

This repository includes a GitHub Actions workflow ([`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml)) that compiles `brainage.wasm`, generates PWA icons, and publishes `web/` automatically.

1. Fork this repository, then open **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
2. Open the **Actions** tab and click **Run workflow** on **Deploy to GitHub Pages**. Your site will publish cleanly at `https://<user>.github.io/<repo>/`.

## Local Build & Development

Requires **Python 3** and the **Emscripten SDK** (`emcc` on `PATH`, or `$EMSDK` set; on Windows activate `emsdk_env.bat` first).

```bash
# 1. Compile the WebAssembly runtime, copy assets, and generate PWA icons into web/wasm/
python tools/build_wasm.py --copy-web

# 2. Serve web/ locally (matches GitHub Pages 1:1)
python tools/serve_web.py --port 8080
```

Then open `http://127.0.0.1:8080/` in your browser. To test GitHub Pages subpath hosting locally, pass `--base-path /brainage-decomp-web/`:

```bash
python tools/serve_web.py --port 8080 --base-path /brainage-decomp-web/
```

## Controls & Features

- **Stylus / Touch Input:** Direct drawing and tapping on the touch screen with high-frequency pointer sampling (`getCoalescedEvents()`) and **Automatic Stylus Palm Rejection** (`Auto` default, configurable to `Off` or `Stylus only` in Settings).
- **Book Ergonomics (Desktop & Tablet):**
  - **Hold-to-Move:** Press and hold (`~330ms`) the bottom center pill to drag the book across the desk.
  - **Hold-to-Resize:** Press and hold (`~330ms`) the bottom corner concentric arc to scale smoothly.
  - **Hold-to-Switch-Hand:** Press and hold (`~330ms`) the hand button in the floating toolbar to swap between Right-Handed (`90° CCW`) and Left-Handed (`90° CW`) layouts.
  - **Compact / Mobile Mode:** Automatically adapts to phones and short viewports while preserving the open/closed book framing.
- **Keyboard Shortcuts:**
  - `Arrow Keys`: D-Pad · `Z` / `X`: `A` / `B` · `A` / `S`: `Y` / `X` · `Enter` / `Shift`: `Start` / `Select` · `Q` / `W`: `L` / `R`
  - `Space`: Pause / Resume · `M`: Mute · `F10`: Frame Step (while paused in Developer View)
- **Opt-In Microphone:** Disabled by default; enable in Settings for voice exercises (`11,025 Hz` browser `AudioWorklet` capture routed directly to the local WASM runtime).
- **Save Data & Automatic Backups:** 256 KiB SRAM flushes automatically to IndexedDB (including background/pagehide guards), keeps rolling automatic backup snapshots with one-click Restore, and supports `.sav` Export/Import.
- **Offline PWA Support:** Installable on desktop, Android, and iOS (*Add to Home Screen*) for offline play once your ROM is cached locally.

## Repository Layout

- `src/decomp/` — Clean-room C/C++ game, middleware (Decuma HWR & ASR HMM), BSS, and header snapshot
- `src/platform/` — Virtualized DS MMIO/VRAM/OAM/Palette backing, 2D/3D PPU, audio/mic/input/FS/SRAM HLE, and generated data tables
- `tools/` — Cross-platform Emscripten build script (`build_wasm.py`), local dev server (`serve_web.py`), manifest/data generators, and headless regression tests
- `assets/` — Clean-room NitroFS file path & SHA-256 manifest (`nitrofs_manifest.json`)
- `web/` — Production Ceramic Frost UI, WebAssembly loader, audio/mic worklets, PWA manifest, and subpath-safe service worker
- `.github/workflows/` — GitHub Pages CI build & deployment workflow
