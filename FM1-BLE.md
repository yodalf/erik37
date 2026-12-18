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
  a fix to a buffer overflow in fm1-base's Bluetooth log that set MASTER to full now and then (see "A noise
  worth knowing about").
- **The cost:** FM-1 only. That fm1-base has no SMK-37 board, so this is a variant of the FM-1 build, not a
  change the SMK-37 builds can take as it is.

Result: image 572,484 B of 581,564 (9.1 KB spare), `.data+.bss` 85,400 B, pool 318,724 B, 65 KB of RAM free
(`ram_layout = "packed"`).

## Building

    git clone -b fm1-ble-midi https://github.com/yodalf/erik37
    cd erik37 && python3 base/tools/build.py app        # the toolchain as base/README.md has it

The package is `app/build/erik37.fwsc`, identity `FM-1_48019300` (sha256
dc7e8c42aa25f7b3194d29cf6b556b0d3c23918e4653b429e9ca29664c6e671b; the build is reproducible). `./build.sh` is as it was
and still names the SMK-37 builds, which this branch cannot make.

The branch is five commits on v1.3: `base/` replaced; the changes to `app/` (four files, 44 lines added, 11
removed) with this note; the change to `base/device/uac_mix.h`; the fix to `base/device/bt_own.c`, first as a
larger buffer, then as bounded writes.

## The changes, one by one

| Where | Change | Why |
| --- | --- | --- |
| `base/` | fm1-base b4bdfc4 (felucca-bsp cfaa97f) in place of Erik37's base | its own Bluetooth stack: 45 KB of flash where JieLi's takes 124 |
| `app/fm1.toml` | `ble = true`, `ble_stack = "own"` | Bluetooth MIDI |
| `app/fm1.toml` | `font_trim = true`, `ram_layout = "packed"` | 17 KB of flash; the RAM as one budget |
| `app/fm1.toml` | `audio_aside = true`, `audio_ahead = true` | a late block never written into the half being played (below) |
| `base/device/radio.c`, `base/device/bt_own.c` | `put_dec_n`, `put_c`: a number and a character never past the buffer's end; `own_diag_line` and `own_cal_log`'s second line written with them | below: the cause of the noise, a bug in fm1-base |
| `base/device/uac_mix.h` | MASTER after the USB tap in integers; zeros at MASTER 0 | below: did not cure the noise; kept, it does no harm |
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
at zero: never at first, then every so often once a session had run a while, sooner on dense music. No crash was
recorded (`fm1_remote.py log`).

**The cause** is a buffer overflow in fm1-base, in the own Bluetooth stack's log, and has nothing to do with the
audio path:

- `own_diag_line` (`base/device/bt_own.c`, `ble_diag` on, the default) writes the link layer's counters to the log
  every 10 s, into `char b[40]`. The line grows with the counters: `1226 4/0 31604/157 3:19 3909 i11843 o102 0`
  is 43 characters with its end. That takes about 30,000 received packets, a few minutes of dense music.
- The function is inlined into `ble_poll`, and the bytes past the buffer fall on `ble_poll`'s saved `r4`. In this
  build `r4` is where the main loop (`fm1_main`) keeps `knob`, the smoothed MASTER pot. So every 10 s MASTER
  became the line's last characters read as a number, and was smoothed back down over the next passes.
- Shown on the device with counters added to the log: the pot's readings 0 throughout, MASTER's position up to
  689,932 (of 4,096). The values found, 0x2A1C and 0x2A1C30 after one smoothing step, are 0x3020 and 0x30203x
  before it: the characters `" 0"` and `"9 0"`, the line's end.
- In full mode that is heard at once, because MASTER is all that stands between the full-level render and the
  speaker. Without `plat_usb_audio_full` the same overflow turns the volume up for a moment, which is easier to
  miss. In another build the register holds something else, and the overflow spoils that instead.

**The fix** on this branch: the line is written with `put_dec_n` and `put_c` (`base/device/radio.c`), which stop
at the buffer's end and keep the line ended. The buffer stays at 40 bytes and the log reads as before: `shim_log`
keeps only a line's first 39 characters, so what no longer goes onto the stack was never shown. `own_cal_log`'s
second line (five numbers, 62 characters at their longest) is written the same way. Bounding the numbers alone
would not do: the separators between them are written one by one and overran as well.

- Run on the FM-1 with the line past its 39 characters: left advertising until the first counter had four digits,
  then played on the dense music that set the noise off. The log shows the line cut at 39
  (`1598 1/0 44477/172 1:19 3831 i28471 o16`), every 10 s, and MASTER stayed where the knob was.
- First fixed with `char b[128]` (commit 6e3bddf, package sha256 459e3352...), which also held on the FM-1. The
  bounded version costs 308 B of flash and gives `ble_poll` its 160-byte frame back (248 with the larger buffer).
- The bounded `own_diag_line` was run on a host under AddressSanitizer: the line above comes out as
  `1226 4/0 31604/157 3:19 3909 i11843 o10`, a short line unchanged, eleven numbers of ten digits inside the
  buffer; the old function, same values, is stopped for writing past `b`.
- Reported to fm1-base with the patch: https://github.com/charlesvestal/fm1-base/issues/131. The other small log
  buffers there fit with the values a device gives, and have no bound either.

What was tried before and was not the cause:

- `audio_aside` / `audio_ahead` (the first guess: a late block played before MASTER was on it). Still on.
- `base/device/uac_mix.h`: MASTER's gain in integers, zeros written at MASTER 0 (the second guess: a float
  register lost to a nested interrupt). It only turned the noise into loud snatches of the music, the garbage gain
  now clipped to full level. Kept: zeros at MASTER 0 do no harm. fm1-base's `uac_mix_test` differs by rounding in
  four checks with it (124,992 for 125,000).
- The pot's converter, the stacks (the interrupts' went 2 KB deep of 7.9) and the divide instruction under
  interrupts (55 million checked divides, none wrong) were each measured on the device and are sound.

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
