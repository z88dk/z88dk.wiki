<!--
  wiki-draft-status: verified
  audience: both
  phase: D
  verified-date: 2026-07-30
  truth: lib/config/z80.cfg; target tree under libsrc
-->

# Platform — Z80 embedded

`+z80` — configuration file `lib/config/z80.cfg`.


## Purpose

Bare **Z80** and **embedded** recipes for machines without a full classic platform port. No host filesystem by default.

Use `+z80` or `+embedded`. Both expose newlib CLIB lines; `+z80` also has classic CPU variants (8080/8085/Rabbit/kc160) in its cfg.

## `+z80` CLIB highlights (from cfg)

| CLIB | Role |
|------|------|
| `classic` | `-lz80_clib` |
| `ixiy` | IX/IY swapped classic |
| `8080` / `8085` | Classic 8080/8085 |
| `r2ka` / `r4k` / `kc160` | Classic alternate CPUs |
| `new` / `sdcc_ix` / `sdcc_iy` | Newlib |

## `+embedded` CLIB (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic embedded clib |
| `new` / `sdcc_ix` / `sdcc_iy` | Newlib (shares z80 newlib CRT path in this tree) |

## Subtypes

Both use `none` / `default` with ROM-oriented appmake on default.

## Example

```text
zcc +z80 -clib=new -vn hi.c -o hi
zcc +embedded -clib=sdcc_iy -vn hi.c -o hi
```

Also see [NewLib--Platform--Embedded](NewLib--Platform--Embedded).

## Tree paths

- `lib/config/z80.cfg`, `lib/config/embedded.cfg`
- Newlib: `libsrc/newlib/target/z80/`


## Always verify

```text
zcc +z80 -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
