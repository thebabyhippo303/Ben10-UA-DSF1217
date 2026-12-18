# Ben10-UA-DSF1217

A Linux native static-recomp test port of **Ben 10: Ultimate Alien – Cosmic Destruction** (PSP, ULUS10542), built during a timed Nimbus bring-up task (DeepSeek 1217, 2026-12-17) with:

- **Nimbus Lifter Kit 07** — translates the game's PSP Allegrex executable to C (`lifted.o`)
- **hashi-lib** — PSP disc (ISO/CSO) and memory-stick I/O
- **Eye of Providence v0.1** — shared renderer (PSP GE display-list decoder + EOP graphics backend)
- An original GPL-3.0 host runtime and launcher, reusing the host written for the UNI port and extended for this game's imports and engine services

License: **GPL-3.0** for our contributions. Official tooling lives in its own repositories. See [PROVENANCE.md](PROVENANCE.md).

[Quick start](#quick-start) · [Launcher](#launcher) · [Controls](#controls) · [Current status](#current-status)

## The Catacombs gameplay

<p align="center">
  <a href="docs/screenshots/catacombs.png"><img src="docs/screenshots/catacombs.png" width="49%" alt="Ben faces the torchlit passage at the start of The Catacombs"></a>
  <a href="docs/screenshots/heavy-strike.png"><img src="docs/screenshots/heavy-strike.png" width="49%" alt="Ben swings a heavy fist after changing into a large brown alien"></a>
  <br>
  <a href="docs/screenshots/shell-attack.png"><img src="docs/screenshots/shell-attack.png" width="49%" alt="Ben attacks in a green, armored alien form"></a>
  <a href="docs/screenshots/transformation.png"><img src="docs/screenshots/transformation.png" width="49%" alt="A green flash surrounds Ben as he changes into a new alien form"></a>
</p>

The Linux port captured Ben and three of his alien forms in the first mission at **2× resolution (960 × 544)**. Select a screenshot to open it at full size.

## Bring your own disc

This repository includes source, scripts and screenshots. It ships no ISO, no decrypted executable, no lifted core, no decrypted data and no third-party binaries. The build scripts derive everything locally from **your own copy of the game disc** and the official tooling installed on your machine.

## Requirements

- Linux x86_64 with an X11 desktop (Xvfb is used during input preparation)
- `clang-20` (or `clang`), `gcc`, `cmake`, `make`, `git`, `7z` (p7zip-full), `curl`, `python3`, `Xvfb`
- Development packages: X11 (`libx11-dev`), libpng (`libpng-dev`), pthread, dl
- [Nimbus Lifter Kit 07](https://github.com/thebabyhippo303/Nimbus-Lifter) (`nimbus-lifter-07` checkout; set `NIMBUS_LIFTER`)
- [Eye of Providence v0.1](https://github.com/thebabyhippo303/eye-of-providence) (set `EOP_DIR`, or let `scripts/build_eop.sh` clone tag `v0.1.0`, bootstrap Dawn/dav1d and build `libsagas_live_graphics.so`)
- About 2 GB free disk for the lifted core

## Quick start

```sh
export NIMBUS_LIFTER=/path/to/nimbus-lifter-07
export EOP_DIR=/path/to/eye-of-providence-release

scripts/build_all.sh "/path/to/Ben 10 - Ultimate Alien - Cosmic Destruction (USA).iso"

scripts/run.sh "/path/to/Ben 10 - Ultimate Alien - Cosmic Destruction (USA).iso"

# or open the graphical launcher
scripts/launcher.sh
```

Individual steps:

| Script | What it does |
|---|---|
| `scripts/setup.sh` | Clones/builds `hashi-lib` into `tools/`, downloads PPSSPP v2.0.1 AppImage (black-box, only to dump the decrypted EBOOT of your own disc), fetches PPSSPP `libkirk` sources at build time and builds `tools/pgddec`, locates the Lifter Kit and Eye of Providence |
| `scripts/build_eop.sh` | Clones the public Eye of Providence `v0.1.0` repo if needed, bootstraps its Dawn/dav1d dependencies and builds `libsagas_live_graphics.so` |
| `scripts/make_core.sh ISO [--force]` | Runs PPSSPP briefly with `DumpFileTypes=1` to obtain `work/ULUS10542.elf`; runs `nimbus-lift --target psp --input ... --out lift --units 64`; verifies `SOURCE-SHA256SUMS` and compiles `lift/source/lifted.o` (ULUS10542 has no INSDIR PGD archives, so that step is skipped) |
| `scripts/build_host.sh` | Compiles `host/*.c` and links against `lift/source/lifted.o`, hashi-lib and Eye of Providence |
| `scripts/run.sh ISO [opts]` | Launches `build/nimbus_impact_host` with the lifted core, your ISO, the memory-stick folder and decrypted inputs |
| `scripts/launcher.sh` | Opens the GTK3 graphical launcher: PLAY, Choose ISO, Build core, internal resolution, window size, fullscreen, HUD, Controls and About dialogs |

All generated data stays under `work/`, `lift/`, `build/` and `tools/`, which are git-ignored.

## Launcher

![The Ben 10 GTK launcher with the core and renderer ready, 2× resolution selected and Play enabled](docs/screenshots/launcher.png)

## Controls

| PSP | Key |
|---|---|
| D-pad | Arrow keys |
| Analog stick | `I` / `J` / `K` / `L` (north, west, south, east) |
| Cross (confirm / attack / select) | `Z` or `Space` |
| Circle | `X` |
| Square | `A` |
| Triangle | `S` |
| Start | `Enter` |
| Select | `BackSpace` |
| L / R | `Q` / `E` |
| Quit | `Escape` |

Host features:

| Key | Action |
|---|---|
| `F1` | Toggle the performance HUD (FPS, frame/emulation time, internal resolution, window size) |
| `F2` | Cycle internal resolution: 1x (480x272) → 2x → 3x → 4x → 6x → 8x / 4K (3840x2176) |
| `F11` or `Alt+Enter` | Toggle fullscreen |

The HUD is rendered in software straight into the presented frame (single `XPutImage`, no flicker). Extra host flags: `--scale N`, `--window WxH`, `--fullscreen`, `--no-hud`.

## Source layout

```
host/host.h        shared structures and host/ABI declarations
host/main.c        argument parsing, ELF/program loading, boot thread, shutdown
host/machine.c     fast guest memory, fiber threads with PSP priority scheduling,
                   virtual clock/vblanks, sync-object wake logic, watchdog, lifted-core hooks
host/hle.c         HLE services (ThreadMan threads/mutexes/FPL/semaphores/event flags/callbacks,
                   SysMem, IO + ms0 devctl, savedata/OSK utility, audio pacing,
                   sceAtrac3plus streaming, scePsmfPlayer movie skip state machine, sceMp3, sceNet stubs,
                   sceGe/sceDisplay/sceCtrl/sceUmd, misc stubs)
host/hle_table.h   import NID/stub table generated for ULUS10542
host/ge.c          GE display-list decoder driving, Eye of Providence submission,
                   X11 presentation, software HUD, resolution selector, fullscreen, audio timing
host/hud_font.h    5x7 bitmap font for the HUD
launcher/launcher.py  GTK3 launcher (PIL-rendered banner, settings, PLAY, Build core, dialogs)
input-tools/pgddec.c  dev-only PGD decryptor helper (shared with the UNI repo)
scripts/           setup / EOP build / core / host build / run / launcher scripts
```

## Current status

Timed bring-up progress:

- Boots through the legal screen, title logo, save/profile flow, main menu, NEW GAME mission/form select, and into the first 3D mission **The Catacombs** with working GE rendering, input, alien transform and 60+ fps.
- Host features: flicker-free software performance HUD, internal resolution selector 1x–4K, fullscreen, resizable aspect-fit window, priority-aware thread scheduler, proper lightweight mutexes, fixed/FPL allocators, PSMF movie-skip state machine, 5-second thread-state watchdog in the log.
- Saving works: the host now reports the Memory Stick as inserted when the game registers its insert/eject callback (it waited for that and reported "Memory Stick was ejected" before); the 384 KB save is created and the profile screen follows.
- The analog stick works (`I` / `J` / `K` / `L`): Ben walks the Catacombs with it.
- Known gaps at this point: intro movies are skipped by the PSMF stub; audio is silent; several PSP services are stubs.

## Timeline (timed bring-up, Owner's clock)

- Task start: 2026-12-17 04:45:20 CST.
- Initial repository push (`a423e12`, host runtime + launcher + scripts + provenance): **51 minutes elapsed**.
- At **51 minutes**, the estimated DeepSeek V4.1 Flash API cost was **$1.37 USD**. We prorated the $6.73 combined total across the 251 timed minutes for [UNI](https://github.com/thebabyhippo303/UNI-PSP-RECOMP-DEEPSEEK1217) and Ben 10.
- Later commits record the elapsed time the Owner gives before each push.

## License and provenance

Our host runtime, launcher, scripts and helper are licensed **GPL-3.0-or-later** (see `LICENSE`). They are original work (the host runtime reused from our UNI port), and the external tools are not bundled and remain under their own terms. See [PROVENANCE.md](PROVENANCE.md).
