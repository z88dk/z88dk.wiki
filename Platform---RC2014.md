<!-- draft:verified -->

# Platform — RC2014 (`+rc2014`)

Config: **`lib/config/rc2014.cfg`**. Modular RC2014 family — **not** `+cpm`, **not** `+hbios` (those are separate targets/cfgs). External narrative: [Using Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK).

## Changelog notes

| Item | Version | Notes |
|------|---------|--------|
| Target migration under `libsrc/target/rc2014` | v2.5 | Classic/newlib CRT paths in cfg |
| 8085 subtypes `acia85` / `uart85` / `basic85` | v2.2+ | **OK** smoke: `+rc2014 -subtype=acia85 -create-app` → `.ihx` |
| Newlib `new` / `sdcc_*` | ongoing | CLIB lines in `rc2014.cfg` |
| APU / Am9511 | v2.1 newlib | see hardware docs / examples |

## Reference card (`lib/config/rc2014.cfg`)

| Item | From `rc2014.cfg` |
|------|-------------------|
| **Target** | `+rc2014` |
| **OPTIONS defaults** | **`-clib=sdcc_iy`**, **`-subtype=basic`**, defines `__RC2014` / `__Z80` |
| **Classic CRT0** | `lib/rc2014_crt0` |
| **Classic CLIB** | `default` → `-lrc2014_clib -lndos` |
| **8085 classic** | CLIB **`rc2014-8085`** (`-m8085`, `8085_crt0`, `-lrc2014-8085_clib`); forced by subtypes `acia85` / `uart85` / `basic85` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lrc2014`, CRT **`libsrc/target/rc2014/rc2014_crt.asm.m4`** |
| **sdcc lib dir** | both sdcc models → **`lib/clibs/sdcc_ix`** |
| **Appmake** | typically **`+rom`** / ihex (`-Cz"+rom …"`), not CP/M disc unless you combine with other workflows |
| **Tree** | `libsrc/target/rc2014/` |

Bare `zcc +rc2014 …` is **newlib** + **subtype=basic**. Classic: **`-clib=default`**. 8085 serial: **`-subtype=acia85`** (sets clib for you).

## Classic vs newlib

| | Classic | Newlib |
|--|---------|--------|
| Select | `-clib=default` or `rc2014-8085` | default OPTIONS, or `-clib=new` / `sdcc_*` |
| Headers | classic | `include/_DEVELOPMENT/common/` |
| Link | `-lrc2014_clib` / `-lrc2014-8085_clib` | `-lrc2014` |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `acia` | startup=0, ROM/ihex |
| `acia85` | startup=2, **`-m8085 -clib=rc2014-8085`** |
| `sio` | startup=4 |
| `uart` | startup=8 |
| `uart85` | startup=16, 8085 + `rc2014-8085` |
| `basic` | startup=32, `-D__BASIC` (**OPTIONS default**) |
| `basic85` | startup=64, 8085 + BASIC |
| `cpm` | startup=128, CP/M-style CRT path on this board target |
| `none` | startup=256 |

## Example shapes

```text
zcc +rc2014 -subtype=cpm -clib=sdcc_iy -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=acia -clib=new -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=acia85 -create-app -vn hi.c -o hi
```

On the Z80 CLIB (newlib default, and classic `-clib=default`), `-lm` links `math32`. `--math32` is the same library. `--math48` links `m` on newlib and `math48` on classic. On the 8085 subtypes (`acia85`, `uart85`, `basic85`), `-lm` links `math32_8085`. This CPU had no default float library before v2.5. `--math-mbf32` selects `mbf32_8085`. Try it when size or speed matters more than the IEEE format.

## External guide

- https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK  
- Local draft: `wiki/external/RC2014-Using-Z88DK.md`

## Always verify

```text
zcc +rc2014 -h
```

## Related

- [Platform](Platform) index · [HBIOS](Platform---HBIOS) · [CP/M](Platform---CPM) (host CP/M is **`+cpm`**, separate cfg)
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
