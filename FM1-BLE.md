# Erik37 for the FM-1 with Bluetooth MIDI

A branch on Erik37 1.3 (`genkigenki/erik37`, v1.3, 649aa27) that gives the FM-1 build Bluetooth MIDI, in and out,
with the sound bank untouched. Not meant to be merged as it is (it is FM-1 only): a working variant to take from.

## Summary

- **Bluetooth MIDI** on the FM-1 build, to and from a computer or tablet, beside USB.
- **How it fits:** Erik37's own base carries JieLi's Bluetooth stack, about 124 KB, and the FM-1 image has 7 KB
  spare. `charlesvestal/fm1-base` now has a stack of its own that takes about 45 KB, so the app is moved onto that
  base. The remaining 25 KB come from `font_trim` (17 KB) and from leaving out the boot animation.
- **Not touched:** the sound bank (392,199 B, byte for byte), the engine, the play and settings screens (the
  FM-1 screenshots still match the golden images).
- **Also:** USB audio always at full level, MASTER for the speaker, headphones and line out only; and
  a change to how MASTER is then put on for the speaker (see "A noise worth knowing about").
- **The cost:** FM-1 only. That fm1-base has no SMK-37 board, so this is a variant of the FM-1 build, not a
  change the SMK-37 builds can take as it is.

Result: image 572,176 B of 581,564 (9.4 KB spare), `.data+.bss` 85,400 B, pool 318,724 B, 65 KB of RAM free
(`ram_layout = "packed"`).

## Building

    git clone -b fm1-ble-midi https://github.com/yodalf/erik37
    cd erik37 && python3 base/tools/build.py app        # the toolchain as base/README.md has it

The package is `app/build/erik37.fwsc`, identity `FM-1_48019300` (sha256
b4154e7aa07f16395b68a0e26cbb95406594176798bb198046fb654030eb43b9; the build is reproducible). `./build.sh` is as it was
and still names the SMK-37 builds, which this branch cannot make.

The branch is three commits on v1.3: `base/` replaced; the changes to `app/` (four files, 44 lines added, 11
removed) with this note; the change to `base/device/uac_mix.h`.

## The changes, one by one

| Where | Change | Why |
| --- | --- | --- |
| `base/` | fm1-base b4bdfc4 (felucca-bsp cfaa97f) in place of Erik37's base | its own Bluetooth stack: 45 KB of flash where JieLi's takes 124 |
| `app/fm1.toml` | `ble = true`, `ble_stack = "own"` | Bluetooth MIDI |
| `app/fm1.toml` | `font_trim = true`, `ram_layout = "packed"` | 17 KB of flash; the RAM as one budget |
| `app/fm1.toml` | `audio_aside = true`, `audio_ahead = true` | a late block never written into the half being played (below) |
| `base/device/uac_mix.h` | MASTER after the USB tap in integers; zeros at MASTER 0 | below: the one change to fm1-base |
| `app/fm1.toml` | `id_prefix = "FM-1_480193"` | an identity that is none of Erik37's own (`FM-1_48019300`) |
| `app/app.h` | `BOARD_SMK37 0` if not defined | that base's build does not define it |
| `app/app.h` | `OBJ_BLE`, at 0xB0000 in `APP_STORE_MAP` | the radio's address |
| `app/app.h` | `ERK_NO_BOOT` | the boot animation left out: boot.c, `ART_BOOT`, `F_TITLE34`, `F_ITAL12` |
| `app/app.c` | `midi_out`: `TO_USB \| TO_BLE` | what is played goes out by Bluetooth too (`midi_poll` already takes every port) |
| `app/app.c` | `plat_usb_audio_full(1)` in `app_init` (FM-1) | USB audio at full level whatever MASTER is at |
| `app/app.c` | the boot state under `#ifndef ERK_NO_BOOT`; `app_splash` draws the play background | the play screen at once |
| `app/tools/gen_assets.py` | no `ART_BOOT`, `F_TITLE34`, `F_ITAL12`; a `PLAIN` factor for the settings pages' lacquer (1.0: as ever) | the boot animation's assets; `PLAIN = 0.0` is 5 KB more if ever needed |

The boot animation was the choice of the person this was made for, over shrinking the samples. A first version
kept it and found the room in the pictures instead: the settings pages and the boot screen without the lacquer's
reflection band (rows of one colour pack to almost nothing), no glow, and `F_TEXT12` / `F_ITAL12` replaced by
the next size. That fits too, with 7 KB spare.

## A noise worth knowing about

With `plat_usb_audio_full(1)`, the FM-1's speaker gave bursts of loud noise, about half a second each, with MASTER
at zero: rarely on quiet music, often on dense music. No crash was recorded (`fm1_remote.py log`); after one, the log
had `gap 000042C2 late 00000003` (TIMER5 held off 17 ms, three times) and the Bluetooth link had not dropped.

In full mode the render is at full level, and the one thing between it and the speaker is the MASTER gain that
`uac_mix` puts on afterwards, in floats, inside the audio interrupt.

- `audio_aside` / `audio_ahead` did not stop it (the first guess: a late block played before MASTER was on it).
  They are still on.
- `base/device/uac_mix.h` is changed on this branch: that gain in integers (16 x 16 bits), and nothing but zeros
  written when MASTER is at 0. No noise in the first use since; that is not proof, and why the float version let
  sound through is not known (a guess: a register that an interrupt nested in the render did not keep).
  fm1-base's `uac_mix_test` then differs by rounding in four checks (124,992 for 125,000).

## Tested

- On one FM-1: installs; Bluetooth MIDI in works (rolls played from a Mac through a BLE-MIDI bridge), the pedals
  release on CC 64 over Bluetooth; USB MIDI and USB audio as before; the screens and the engine as before.
- In the host simulator: `play-fm1.txt` passes without its two `expect boot` lines; the four FM-1 screenshots
  match their golden images; `target_budget.py` gives the same figures as 1.3 (20 voices: 45.8 % typical,
  64.6 % worst at 320 MHz).
- Not tested: MIDI out over Bluetooth on a receiver; the radio's own CPU load beside 20 voices (the budget test
  does not count it); settings and presets saved by 1.3 read back on this base; the SMK-37 builds (not built).
- `app/tests/fm1_pkg_test.py` does not run on this base (`fm1pkg_make.BOARDS` is gone); its three checks pass
  by hand. fm1-base's `installer-fast-py` fails one resource-region check, in an untouched fm1-base too.

## Licence

These changes are offered under Erik37's own terms, MPL-2.0. fm1-base and felucca-bsp are their authors', under
their licences; the sound bank in the package is Erik37's (Salamander Grand Piano V3, Alexander Holm, CC BY 3.0).
