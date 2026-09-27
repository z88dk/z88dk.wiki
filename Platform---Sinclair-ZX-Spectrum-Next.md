<!-- draft:verified -->

**Classic library narrative for the ZX Spectrum Next only (`+zxn`).** This is **not** the 48/128 Spectrum target (`+zx` / `lib/config/zx.cfg`). Much third-party documentation assumes **newlib**. Classic remains strong for multi-machine portability and out-of-the-box consoles, graphics, and trackers.

| Need | Page |
|------|------|
| **Flags, CLIB, subtypes, CRT paths** for Next | [Platform — ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn) |
| **48/128 Spectrum** (`+zx`) | [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) |
| Live help | `zcc +zxn -h` |

Config: **`lib/config/zxn.cfg`** only (default **`-mz80n -clib=sdcc_iy`** — newlib). For the classic recipes on this page, pass **`-clib=classic`** explicitly. Do not mix `+zx` libraries or appmake `+zx` subtypes into Next builds.

# Hardware summary

* Z80n @ 3.54, 7, 14, 28 MHz
* 1–2 MB RAM (model dependent)
* Audio: AY-3-8912 ×3

## Classic library support (`+zxn -clib=classic`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics
* [x] Hires graphics
* [x] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [x] Arkos2 Player (AY)
    * [x] WYZ Player (AY)
    * [x] Vortex tracker (AY)
* [x] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [x] File I/O (typically `-lesxdos` for esxDOS-style APIs)
* [x] Interrupts
* [ ] RS232

The classic `+zxn` port merges ideas from `+zx` and `+ts2068` with Next-specific modes (layer 2, tilemap, etc.). Development continues.

# Compilation (RAM programs)

```text
zcc +zxn -clib=classic -create-app -subtype=nex program.c
```

A `.nex` file is created for real hardware or emulators. Classic **`-clib=classic`** links **`-lndos`** by default (`lib/config/zxn.cfg`); an explicit `-lndos` is optional.

Other useful **subtypes** (from `zxn.cfg`): `default` / `zxn` / `tap`, `sna`, `snx`, `bin`, and DOT variants (`dot`, `dot-n`, `dotx`, `dotx-n`, `dotn`, `dotn-n`). Prefer `zcc +zxn -h` for the live list.

# Compilation (DOT commands)

```text
zcc +zxn -clib=classic -create-app -subtype=dot -o program program.c
```

Produces a DOT command for the NextOS command line. DOT images are size-limited (historically ~8k for basic DOT). For DOT commands the ROM printer is often useful:

```text
-pragma-redirect:fputc_cons=fputc_cons_rom_rst
```

# Newlib note

Without `-clib=classic`, **`+zxn` defaults to newlib + zsdcc (`sdcc_iy`)**. Example:

```text
zcc +zxn -subtype=nex -create-app prog.c
```

Newlib CRT: `libsrc/newlib/target/zxn/`. See [Newlib overview](Newlib-Overview) and [Compilers](Compilers).

# Floating point

From v2.5, `-lm` links `math32_z80n` on the default newlib CLIB (`sdcc_iy`, and also `new` / `sdcc_ix`) and on `-clib=classic`. `--math32` is the same link. Before v2.5, classic `-lm` was `genmath_z80n` and newlib `-lm` was the 48-bit library `m`.

Classic `--genmath` links `genmath_z80n`. Newlib `--genmath` links `genmath` with no `_z80n` suffix. Classic `--math48` links `math48_z80n`. Newlib `--math48` links `m`. zsdcc still stores a 4-byte IEEE value, so that newlib `--math48` link does not keep a 48-bit mantissa.

`-lmz` links `mzx`, the classic ROM calculator (`Z88MATHLIB` in `zxn.cfg`). Use it with `-clib=classic`. `--math16` is the half-float adjunct; pair it with `-lm` when you need printf. Flag summary: [Platform — ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn).

# File IO

With classic, default **`-lndos`** only supplies fcntl stubs. Real file operations via `<stdio.h>` / `<fcntl.h>` need **`-lesxdos`** (or another FS library) on the command line; put that library **before** any explicit `-lndos`. Newlib file I/O follows the CRT and optional third-party packages.

# Generic console screen modes

The generic console supports switching between:

* Mode 0 = Standard ZX screen (256×192)
* Mode 1 = Timex screen 1 (256×192)
* Mode 2 = Timex high colour (256×192)
* Mode 6 = Timex hires (512×192)
* Mode 64 = Tilemap 40×32
* Mode 65 = Tilemap 40×32 (no attributes)
* Mode 66 = Tilemap 80×32
* Mode 67 = Tilemap 80×32 (no attributes)
* Mode 128 = Layer2 256×192 8 bpp

Colours for Timex hires can be modified by OR-ing the mode value:

| Value | Colour |
|-------|--------|
| 0x00 | Black on white |
| 0x08 | Blue on yellow |
| 0x10 | Red on cyan |
| 0x18 | Magenta on green |
| 0x20 | Green on magenta |
| 0x30 | Yellow on blue |
| 0x38 | White on black |

## Tilemap mode

When the tilemap is active the display is taken over. Default addresses used by the classic driver: tile definitions `$4c00`, tilemap `$6c00`. On startup the palette is set up for colours from `<conio.h>`.

With attribute tilemap modes (64, 66), `textcolor()` and related calls affect printed characters.

`IOCTL_GENCON_SET_FONT32` and `IOCTL_GENCON_SET_UDGS` copy 8×8 glyphs into tile definitions (background index 0, foreground `CLIB_TILES_PALETTE_SET_INDEX`, default 1). The driver can use alternate tilemap addresses if reconfigured.

## Graphics

Classic graphics operations work across the modes above. In tilemap mode call `zxn_create_tilemap_graphics()` from `<arch/zxn.h>` before plotting.

You can draw on layer 2 while printing text on a ULA screen via `zxn_set_graphics_mode()` in `<arch/zxn.h>`. Unlike the ioctl mode switch, that path does not clear the graphics screen automatically — use `clg()`.

### Sprites

`<arch/zxn/sprites.h>` wraps Next sprite hardware. Example: [examples/zxn/classic/level2_sprites](https://github.com/z88dk/z88dk/tree/master/examples/zxn/classic/level2_sprites).

# Related

* [Platform — ZX Spectrum Next (zxn) flags](Platform---ZX-Spectrum-Next-zxn)
* [Platform — ZX Spectrum](Platform---Sinclair-ZX-Spectrum)
* [Platform — Timex TS2068](Platform---Timex-TS2068)
* [Tool — zcc](Tool---zcc) · [Tool — appmake](Tool---appmake)
