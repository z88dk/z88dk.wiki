<!-- draft:verified -->

# Platform — ZX Spectrum Next (`+zxn`)

## Classic and newlib

`lib/config/zxn.cfg` provides:

| CLIB | World |
|------|--------|
| `classic` | classic + z80n CRT0 |
| `new` / `sdcc_ix` / `sdcc_iy` | newlib |

Appmake: `-Cz+zxn`. Arkos on +zxn noted in changelog v2.3. Prefer this page + `zcc +zxn -h` for flags; [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) for narrative.

`+zxn` — configuration file `lib/config/zxn.cfg`.

## Purpose

**`+zxn`** is the Spectrum Next target name in `lib/config/zxn.cfg`.

There is also a historical / narrative page: [Platform — Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next). Prefer **cfg + this page** for compile flags; use the Sinclair page for machine background if it still matches.

## What to do first

```text
zcc +zxn -h
```

Read the printed `-clib` and `-subtype` list for your build. Newlib recipes exist on `zxn` in this tree (cfg contains `__Z88DK_NEWLIB`).

## Related

- [Platform — Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) for classic Spectrum
- [Platform — Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next)
- Tree docs under `doc/` and Next-specific examples where present

## Always verify

```text
zcc +zxn -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
