# Platform — ZX Spectrum Next (`+zxn`)

This page is newlib for the Spectrum Next. A bare `zcc +zxn` build uses `-mz80n` and `-clib=sdcc_iy`.

Classic Next graphics and consoles: [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next).

The 48K and 128K Spectrum uses `+zx`: [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum).

## Defaults

| Choice | Result |
|--------|--------|
| CPU | Z80N (`-mz80n`) |
| Library | newlib, zsdcc, IY reserved (`-clib=sdcc_iy`) |
| Packaging | Next app (`+zxn`) |

`-clib=new` is newlib with sccz80. `-clib=sdcc_ix` is newlib with zsdcc and IX free.

## Floating point

From v2.5, `-lm` links `math32_z80n` on `-clib=sdcc_iy`, `-clib=sdcc_ix`, and `-clib=new`. `--math32` is the same library. Before v2.5, newlib `-lm` was the 48-bit library `m`.

`--genmath` on newlib links `genmath` with no `_z80n` suffix. `--math48` on newlib links `m`. zsdcc still stores a 4-byte IEEE value, so that link does not keep a 48-bit mantissa. `--math16` is the half-float adjunct. Pair it with `-lm` when you need printf.

Classic `-lm`, `--genmath`, `--math48`, and the ROM library `-lmz` are on the [classic Next page](Platform---Sinclair-ZX-Spectrum-Next).

## Subtypes

| Subtype | You get |
|---------|---------|
| `default` / `zxn` / `tap` | A Next program |
| `bin` | A raw binary |
| `sna` / `snx` | A snapshot |
| `nex` | A `.nex` file for NextOS or an emulator |
| `dot` / `dotx` | An esxDOS DOT command |
| `dot-n` / `dotx-n` / `dotn` / `dotn-n` | A DOT or DOTN command with NextOS defines |
| `none` | No packaging |

The live list is `zcc +zxn -h`.

Appmake stores a `nex` program that starts below `$4000` in its own 16K bank. The `.nex` file starts with a stub. The stub writes `nextreg $50` and `nextreg $51`, then jumps to the program.

## Example

```text
zcc +zxn -subtype=nex -create-app prog.c
```

## Related

* [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) — classic features and screen modes
* [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) — 48/128 classic `+zx`
* [Newlib overview](Newlib-Overview) · [Compilers](Compilers)
* [Tool — zcc](Tool---zcc) · [Tool — appmake](Tool---appmake)
* Examples: `examples/zxn/` (classic layer2 sprites, etc.)
