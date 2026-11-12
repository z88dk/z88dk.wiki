# Platform — RC2014 (`+rc2014`)

This page is newlib for the RC2014. A bare `zcc +rc2014` build uses `-clib=sdcc_iy` and subtype `basic`. That name selects zsdcc with `--reserve-regs-iy` and links the same newlib as `-clib=sdcc_ix`. The file you get is an Intel hex ROM image.

Classic Z80 for this board: add `-clib=default`. Host CP/M is a different target: [Platform — CP/M](Platform---CPM). RomWBW is [HBIOS](Platform---HBIOS).

Longer hardware notes: [Using Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK).

## Subtypes

| Subtype | You get |
|---------|---------|
| `acia` | ACIA serial, ROM image |
| `acia85` | ACIA serial on the 8085 module |
| `sio` | SIO serial, ROM image |
| `uart` | UART, ROM image |
| `uart85` | UART on the 8085 module |
| `basic` | BASIC ROM (the default) |
| `basic85` | BASIC on the 8085 module |
| `cpm` | CP/M-style startup on this board |
| `none` | No packaging |

The 8085 subtypes set the 8085 library for you.

## Examples

```text
zcc +rc2014 -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=acia -clib=new -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=cpm -vn hi.c -o hi -create-app
zcc +rc2014 -subtype=acia85 -create-app -vn hi.c -o hi
```

On the default Z80 library, `-lm` links `math32`. `--math32` is the same library. `--math48` links `m`. On the 8085 subtypes (`acia85`, `uart85`, `basic85`), `-lm` links `math32_8085`. This CPU had no default float library before v2.5. `--math-mbf32` selects `mbf32_8085`. Try it when size or speed matters more than the IEEE format. Classic `-clib=default` uses `math48` when you pass `--math48`.

The live flag list is `zcc +rc2014 -h`.

## Related

- [Platform](Platform) index · [HBIOS](Platform---HBIOS) · [CP/M](Platform---CPM)
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
