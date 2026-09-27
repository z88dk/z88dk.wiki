<!-- draft:verified -->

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

These `lib/config/<name>.cfg` files define `__Z88DK_NEWLIB` recipes. **Each target has its own cfg** — do not share subtypes or default CLIBs across rows. Platform pages now carry a **reference card** (CRT, CLIB, subtypes, tree paths).

| Target | Config | Default OPTIONS (approx.) | Select newlib | Platform page |
|--------|--------|---------------------------|---------------|---------------|
| `cpm` | `cpm.cfg` | classic `default` | **`-clib=new` / `sdcc_*`** (not subtype) | [CP/M](Platform---CPM) |
| `zx` | `zx.cfg` | classic `default` | `-clib=new` / `sdcc_*` | [ZX Spectrum](Platform---Sinclair-ZX-Spectrum) |
| `zxn` | `zxn.cfg` | **newlib `sdcc_iy`**, `-mz80n` | bare `+zxn` or `-clib=new` / `sdcc_*` | [ZXN flags](Platform---ZX-Spectrum-Next-zxn) |
| `sms` | `sms.cfg` | classic `default` | `-clib=new` / `sdcc_*` | [SMS](Platform---SMS) |
| `rc2014` | `rc2014.cfg` | **newlib `sdcc_iy`**, subtype `basic` | bare `+rc2014` or `-clib=new` / `sdcc_*` | [RC2014](Platform---RC2014) |
| `yaz180` | `yaz180.cfg` | **newlib `sdcc_iy`**, subtype `app` | bare or `-clib=new` / `sdcc_*` | [YAZ180](Platform---YAZ180) |
| `scz180` | `scz180.cfg` | **newlib `sdcc_iy`**, subtype `hbios` | bare or `-clib=new` / `sdcc_*` | [SCZ180](Platform---SCZ180) |
| `hbios` | `hbios.cfg` | **newlib `sdcc_iy`** | bare or `-clib=new` / `sdcc_*` | [HBIOS](Platform---HBIOS) |
| `z80` | `z80.cfg` | **newlib `sdcc_iy`** | bare or `-clib=new` / `sdcc_*` | [Z80 embedded](Platform---Z80-Embedded) |
| `z180` | `z180.cfg` | **newlib `sdcc_iy`** | bare or `-clib=new` / `sdcc_*` | [Z180](Platform---Z180) |
| `embedded` | `embedded.cfg` | classic `default` | `-clib=new` / `sdcc_*` | [Z80 embedded](Platform---Z80-Embedded) |

**`+zx` vs `+zxn`**, **`+cpm` vs board `cpm` subtypes**, and **`+z80` vs `+embedded`** are different configs — open the platform reference card for that target only.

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

## Maths

From v2.5, newlib `-lm` is **math32** (IEEE binary32), the same selection as `--math32`. On Z180 that is `math32_z180`. Before v2.5, newlib `-lm` was math48 (`m`, and `m_z180` on Z180). `--math48` still selects that 6-byte library. z80asm only pulls members whose CPU matches `-m`. There is no newlib 8080 / 8085 / vm1 / gbz80 float clib. Use classic for those CPUs.

`+zx81` and `+lambda` `-lm` stay `genmath_zx81`. ROM maths stays `-lmz`: `+zx` and classic `+zxn` `mzx`, `+ts2068` `m2068`, `+cpc` `cpc_math`, `+z88` `z88_math`, `+zx81` `m81`, `+lambda` `mlambda_tiny`. See [Classic Maths Libraries](Classic--Maths-Libraries).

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
