<!--
  wiki-draft-status: verified
  audience: both
  phase: A/C
  verified-date: 2026-07-30
  truth: lib/config/*.cfg Z88DK_NEWLIB, include/_DEVELOPMENT, libsrc/target
-->

# Newlib overview

Newlib is z88dk’s second C library world. It aims at a large subset of modern C library behaviour on 8-bit targets. Classic remains the default for most machines.

For a longer historical intro, see [Introduction](Introduction). This page is the short, cfg-backed map.

## When to use newlib

| Use newlib when | Prefer classic when |
|-----------------|---------------------|
| You need a newlib-only target (`+hbios`, `+rc2014`, `+yaz180`, `+scz180`, bare `+z80` / `+z180` recipes, …) | You target one of the many classic-only machines |
| You want `-clib=sdcc_iy` / `sdcc_ix` on a supported target | You need 8080/8085/gbz80 classic products |
| You use FatFs / dual-stack CP/M file I/O as documented for newlib | You only need classic stdio and platform helpers |

## Targets with newlib CLIB (this tree)

These `lib/config/<name>.cfg` files define `__Z88DK_NEWLIB` recipes (verified by search):

| Target | Typical `zcc` | Notes |
|--------|---------------|--------|
| `cpm` | `+cpm -clib=new` or `sdcc_iy` | Host CP/M filesystem via newlib CRT |
| `zx` | `+zx -clib=new` / `sdcc_*` | Spectrum newlib CRT |
| `zxn` | `+zxn -clib=…` | Spectrum Next |
| `sms` | `+sms -clib=…` | Master System |
| `rc2014` | `+rc2014 -clib=new` / `sdcc_*` | Subtypes: acia, sio, uart, cpm, basic, 8085 variants |
| `yaz180` | `+yaz180 -clib=…` | Subtypes: rom, app, cpm |
| `scz180` | `+scz180 -clib=…` | SCZ180 board family |
| `hbios` | `+hbios -clib=…` | RomWBW HBIOS |
| `z80` | `+z80 -clib=…` | Bare / embedded style |
| `z180` | `+z180 -clib=…` | Bare Z180 |
| `embedded` | `+embedded -clib=…` | Embedded recipe |

Platform pages: [RC2014](Platform---RC2014), [YAZ180](Platform---YAZ180), [SCZ180](Platform---SCZ180), [HBIOS](Platform---HBIOS), [Z180](Platform---Z180), [Z80 embedded](Platform---Z80-Embedded).

## Compilers

| CLIB (typical) | Compiler |
|----------------|----------|
| `-clib=new` | sccz80 |
| `-clib=sdcc_ix` | zsdcc |
| `-clib=sdcc_iy` | zsdcc with `--reserve-regs-iy` |

See [Compilers](Compilers). Library search path for `sdcc_iy` is often still `lib/clibs/sdcc_ix` — read the cfg.

## Headers and CRT

- Headers: `include/_DEVELOPMENT/common/`
- CRT: path in cfg `crt0=` (often `libsrc/target/<name>/<name>_crt.asm.m4`)
- Detail: [Headers: classic and newlib](Headers-Classic-vs-Newlib)

## File I/O

On CP/M-style subtypes you may have:

1. **BDOS / FCB** style `open` / `read` / `write` for the host filesystem
2. **FatFs** `f_*` for block devices (optional third-party install via `z88dk-lib`)

These stacks are independent. Policy and install recipes: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs).

## Examples

- Tree: `libsrc/_DEVELOPMENT/EXAMPLES`
- Compile lines are often at the top of each `.c` file
- RC2014-focused guide: [Using Z88DK (RC2014 wiki)](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK)

## Related

- [Classic-Overview](Classic-Overview)
- [NewLib--Adding](NewLib--Adding)
- [NewLib--Platform--Embedded](NewLib--Platform--Embedded)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
