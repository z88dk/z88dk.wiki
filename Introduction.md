<!-- draft:verified | prev:Introduction.original.md -->

# Introduction (newlib)

**This page is only about newlib.** It is not the first page for classic users.

- Classic users: [Classic-Overview](Classic-Overview) · [Getting started](Getting-Started)
- Newlib short map: [Newlib overview](Newlib-Overview)
- Word list: [Glossary](Glossary)

## What newlib is

Newlib aims at a large subset of modern C library behaviour on 8-bit targets. It is written mainly in assembly, is configurable with pragmas and CRT options, and supports several hardware and OS-style targets that classic does not cover in the same way.

It is **not** the default for most classic machines. Select it with a newlib **CLIB** on a target that defines one.

## When to use it

| Prefer newlib | Prefer classic |
|---------------|----------------|
| `+rc2014`, `+hbios`, `+yaz180`, `+scz180`, bare `+z80` / `+z180` / `+embedded` recipes | One of the many classic-only platforms |
| `-clib=sdcc_iy` / `sdcc_ix` on a supported target | 8080 / 8085 / gbz80 classic products |
| FatFs / dual-stack CP/M file I/O as documented | Simple classic stdio + platform helpers |

## Targets with newlib recipes (this tree)

Verified by `lib/config/*.cfg` containing `__Z88DK_NEWLIB`:

`+cpm`, `+embedded`, `+hbios`, `+rc2014`, `+scz180`, `+sms`, `+yaz180`, `+z180`, `+z80`, `+zx`, `+zxn`

## Compilers

| CLIB | Compiler |
|------|----------|
| `-clib=new` | sccz80 |
| `-clib=sdcc_ix` | zsdcc |
| `-clib=sdcc_iy` | zsdcc + reserve IY |

See [Compilers](Compilers). Example:

```text
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
```

## Headers and examples

| | |
|--|--|
| Headers | `include/_DEVELOPMENT/common/` |
| Examples | `libsrc/_DEVELOPMENT/EXAMPLES` |
| CRT path | `crt0=` in `lib/config/<target>.cfg` |

Do not mix classic-only includes (for example some `features.h` uses) with newlib CLIBs. See [Headers: classic and newlib](Headers-Classic-vs-Newlib).

## File I/O

- Host CP/M FCB `open` / `read` / `write` on suitable subtypes
- Optional FatFs `f_*` via [z88dk-lib](Tool---z88dk-lib)

Detail: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs).

## Related

- [Newlib overview](Newlib-Overview)
- [NewLib--Adding](NewLib--Adding)
- [NewLib--Platform--Embedded](NewLib--Platform--Embedded)
- [Getting started](Getting-Started)
- [Home](Home)
