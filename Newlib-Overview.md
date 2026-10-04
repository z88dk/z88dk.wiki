# Newlib overview

Newlib is z88dk’s second C library world. It aims at a large subset of modern C library behaviour on 8-bit targets. Classic remains the default for most machines.

For a longer historical intro, see [Introduction](Introduction). This page is the short map of newlib targets.

## When to use newlib

| Use newlib when | Prefer classic when |
|-----------------|---------------------|
| You need a newlib-only target (`+hbios`, `+rc2014`, `+yaz180`, `+scz180`, bare `+z80` / `+z180` recipes, …) | You target one of the many classic-only machines |
| You want `-clib=sdcc_iy` / `sdcc_ix` on a supported target | You need 8080/8085/gbz80 classic products |
| You use FatFs / dual-stack CP/M file I/O as documented for newlib | You only need classic stdio and platform helpers |

## Targets with newlib CLIB (this tree)

Each row is one `zcc` target. The classic machine page, when one exists, stays on the classic library. This table is the newlib select line.

| Target | Usual newlib build | Page |
|--------|--------------------|------|
| `+cpm` | `-clib=new`, `-clib=sdcc_ix`, or `-clib=sdcc_iy` | This page. Classic: [CP/M](Platform---CPM) |
| `+zx` | `-clib=new`, `-clib=sdcc_ix`, or `-clib=sdcc_iy` | This page. Classic: [ZX Spectrum](Platform---Sinclair-ZX-Spectrum) |
| `+zxn` | bare `+zxn` (`-clib=sdcc_iy`, `-mz80n`) | [Spectrum Next](Platform---ZX-Spectrum-Next-zxn) |
| `+sms` | `-clib=new` or `-clib=sdcc_iy` | This page. Classic: [SMS](Platform---SMS) |
| `+rc2014` | bare `+rc2014` (`-clib=sdcc_iy`, subtype `basic`) | [RC2014](Platform---RC2014) |
| `+yaz180` | bare `+yaz180` (`-clib=sdcc_iy`) | [YAZ180](Platform---YAZ180) |
| `+scz180` | bare `+scz180` (`-clib=sdcc_iy`) | [SCZ180](Platform---SCZ180) |
| `+hbios` | bare `+hbios` (`-clib=sdcc_iy`) | [HBIOS](Platform---HBIOS) |
| `+z80` | bare `+z80` (`-clib=sdcc_iy`) | [Z80 embedded](Platform---Z80-Embedded) |
| `+z180` | bare `+z180` (`-clib=sdcc_iy`) | [Z180](Platform---Z180) |
| `+embedded` | `-clib=new` or `-clib=sdcc_iy` | [Z80 embedded](Platform---Z80-Embedded) |

`+zx` and `+zxn` are different machines. `+cpm` and an RC2014 `-subtype=cpm` build are different machines. `+z80` and `+embedded` are different targets.

### CP/M

Classic CP/M is [Platform — CP/M](Platform---CPM).

```text
zcc +cpm -clib=new -vn hi.c -o hi
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
zcc +cpm -clib=sdcc_iy -subtype=default -create-app -o hi hi.c
```

A subtype selects the disc image or a `.com` file. It does not select newlib. Newlib CP/M is Z80-class. 8080 and 8085 CP/M stay on the classic page. File I/O: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs).

### ZX Spectrum 48/128

Classic Spectrum is [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum).

```text
zcc +zx -clib=sdcc_iy -create-app prog.c
```

### Master System

Classic SMS is [Platform — SMS](Platform---SMS).

```text
zcc +sms -clib=sdcc_iy -create-app prog.c
```

A short `printf` program can fail to link because `_stdout` is undefined. Use a newlib example under `libsrc/_DEVELOPMENT/EXAMPLES`, or stay on the classic page for a console program.

## Compilers

| CLIB (typical) | Compiler |
|----------------|----------|
| `-clib=new` | sccz80 |
| `-clib=sdcc_ix` | zsdcc |
| `-clib=sdcc_iy` | zsdcc with `--reserve-regs-iy` |

See [Compilers](Compilers).

## Headers

- Headers: `include/_DEVELOPMENT/common/`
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
