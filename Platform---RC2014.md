<!-- draft:verified -->

# Platform — RC2014

## Changelog notes

| Item | Version | Notes |
|------|---------|--------|
| Target migration under `libsrc/target/rc2014` | v2.5 | Classic/newlib CRT paths in cfg |
| 8085 subtypes `acia85` / `uart85` / `basic85` | v2.2+ | **OK** smoke: `+rc2014 -subtype=acia85 -create-app` → `.ihx` |
| Newlib `new` / `sdcc_*` | ongoing | CLIB lines in `rc2014.cfg` |
| APU / Am9511 | v2.1 newlib | see hardware docs / examples |

`+rc2014` — configuration file `lib/config/rc2014.cfg`.

## Purpose

RC2014 family board support. Classic and newlib recipes both appear in the cfg.

## CLIB recipes (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic-style `-lrc2014_clib` |
| `rc2014-8085` | 8085 build (`-m8085`, 8085 CRT / libs) |
| `new` | Newlib + sccz80 |
| `sdcc_ix` / `sdcc_iy` | Newlib + zsdcc (`sdcc_iy` still links `lib/clibs/sdcc_ix` libraries) |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `acia` | startup=0, ROM/ihex appmake |
| `acia85` | 8085 + `rc2014-8085` |
| `sio` | startup=4 |
| `uart` / `uart85` | UART CRTs; 8085 variant |
| `basic` / `basic85` | BASIC environment defines |
| `cpm` | startup=128, CP/M style |
| `none` | startup=256 |

## Example shapes

```text
zcc +rc2014 -subtype=cpm -clib=sdcc_iy -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=acia -clib=new -vn hi.c -o hi -create-app
```

## External guide

Deep RC2014-oriented notes (install, serial, CP/M, HBIOS):

- https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK

Local draft copy: `wiki/external/RC2014-Using-Z88DK.md`.

## Tree paths

- Config: `lib/config/rc2014.cfg`
- Target sources: `libsrc/target/rc2014/` (CRT m4 path is in the cfg)

## Always verify

```text
zcc +rc2014 -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
