# Provenance

This repository is a pre-release interpretation of a Nimbus bring-up task: produce a Linux static recomp of *Ben 10: Ultimate Alien – Cosmic Destruction* (PSP, ULUS10542) at the same level as the UNI-PSP-RECOMP-DEEPSEEK1217 port, reusing its code, under GPL-3.0.

## What is ours (GPL-3.0-or-later)

Written for the Ben 10 task on 2026-12-17 (DeepSeek 1217), reusing the original host runtime written for UNI-PSP-RECOMP-DEEPSEEK1217:

- `host/host.h` — host structures and ABI declarations.
- `host/main.c` — CLI, ELF/program loading, boot thread setup, teardown.
- `host/machine.c` — guest fast memory, cooperative fiber threads with PSP-priority scheduling, virtual time/vblank pacing, synchronization wake logic, watchdog, lifted-core hook functions; ELF load advances the heap past loaded segments and block allocations are aligned.
- `host/hle.c` — HLE implementations of the imported PSP user-mode services: ThreadMan threads/mutexes/FPL/semaphores/event flags/mailboxes/callbacks/lightweight mutexes, SysMem allocation, module loading, stdio/IO + ms0 devctl (free space / callback), savedata/OSK utility, audio channel pacing, an ATRAC3plus RIFF/stream parser with silent PCM decode, a minimal scePsmfPlayer state machine that skips FMVs cleanly, sceMp3/sceNet stubs, GE/display/controller/UMD services, misc stubs. Ben 10-specific additions: mutex/FPL allocators, scePsmfPlayer state machine, ms0 devctl free-space and callback commands, Atrac GetBufferInfoForResetting, sceMp3/sceNet/scePower/sceRtc/sceWlan/sceImpose stubs, thread exit-status recording.
- `host/hle_table.h` — import stub/NID table for ULUS10542 (addresses and NIDs derived from the user's own executable at lift time; names mapped from pspsdk headers and the executable).
- `host/ge.c`, `host/hud_font.h` — GE display-list decode driver over Eye of Providence's decoder, frame presentation through Eye of Providence + X11, PNG snapshots, flicker-free software performance HUD blended into the frame, internal resolution selector up to 4K, fullscreen toggle, aspect-preserving scaling, audio timing hooks.
- `launcher/launcher.py` — GTK3 graphical launcher (PIL-rendered banner, settings, PLAY, Build core, Controls/About dialogs).
- `input-tools/pgddec.c` — dev-only input-preparation helper that decrypts PGD data using the libkirk API.
- `scripts/*.sh` — dependency setup, EBOOT dump, lifting, PGD decryption, EOP build, host build and launch scripts.

## External components (not bundled here)

| Component | Source | How it is used |
|---|---|---|
| Nimbus Lifter Kit 07 | https://github.com/thebabyhippo303/Nimbus-Lifter (user-supplied checkout, `NIMBUS_LIFTER`) | Translates the user's decrypted EBOOT ELF into C (`lift/source/`, `lift/media/relocated.elf`). Generated output stays local and is git-ignored. |
| hashi-lib | https://github.com/thebabyhippo303/hashi-lib | Linked into the host for PSP disc (ISO/CSO) and memory-stick file I/O (`libhashi_psp_io.a`, `libhashi_psp_cso.a`). Fetched and built by `scripts/setup.sh`. |
| Eye of Providence v0.1 | https://github.com/thebabyhippo303/eye-of-providence (tag `v0.1.0`, commit `cc20849`, API v3) | Renderer shared library (`libsagas_live_graphics.so`), public headers (`include/providence/eop.h`), and the PSP GE decoder sources (`runtime/nimbus-psp-hle/src/ge/*.c`) compiled into the host by `scripts/build_host.sh`. `scripts/build_eop.sh` builds it from source. |
| PPSSPP v2.0.1 AppImage | https://github.com/hrydgard/ppsspp/releases | Dev-only black-box input-preparation tool. `scripts/make_core.sh` runs it briefly with `DumpFileTypes=1` on the user's own ISO to obtain the decrypted EBOOT dump; no PPSSPP code is in the port. |
| PPSSPP libkirk | https://github.com/hrydgard/ppsspp (`ext/libkirk`, GPLv2) | Dev-only source fetched at build time by `scripts/setup.sh` to compile `tools/pgddec`, the PGD input helper. Not linked into the host and not committed. |
| pspsdk headers | local PSP toolchain | Used only to map import NIDs to function names for `work/imports-named.tsv` / `host/hle_table.h`. No pspsdk code is copied into the port. |

## Reference material (read, not copied)

- Nimbus PSP HLE/runtime sources (`~/nimbus/runtime/nimbus-psp-hle`) were consulted for behavior of thread scheduling, audio pacing, lightweight mutexes, savedata/OSK utility status flows, ms0 devctl commands, sceAtrac buffer-info reset and the GE callback contract. The host code here is an independent implementation against the Nimbus Lifter's documented C ABI; no Nimbus source file was copied line by line.
- `TNRP-Declassified-Recomp-Survival-Guide.md` (nimbusrecomp.org/textbook) for the general recomp workflow.
- The UNI-PSP-RECOMP-DEEPSEEK1217 repository (also ours) for the base host, launcher and scripts.

## Game data

No game code, executable, lifted translation, texture, audio, movie, ISO or save file is included. Every game-derived file is produced locally from the user's own ISO by the scripts and is excluded from git by `.gitignore`.

## License

Our contributions in this repository are licensed under the GNU General Public License v3.0 or later (see `LICENSE`). Third-party tooling fetched by the scripts keeps its own license.
