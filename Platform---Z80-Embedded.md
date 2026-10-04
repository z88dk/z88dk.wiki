# Platform — Z80 embedded (`+z80` / `+embedded`)

Two targets for a bare board. Longer newlib notes: [Newlib — embedded](NewLib--Platform--Embedded).

## `+z80`

This target is newlib. A bare `zcc +z80` build uses `-clib=sdcc_iy`. The default subtype writes a ROM image.

Classic Z80 on this target: add `-clib=classic`. Other classic CPU libraries on `+z80` are `ixiy`, `8080`, `8085`, `vm1`, `r2ka`, `r4k`, `r6k`, and `kc160`.

| Subtype | You get |
|---------|---------|
| `default` | A ROM image |
| `none` | No packaging |

`-clib=new` is the same newlib with sccz80.

## `+embedded`

This target is classic. A bare `zcc +embedded` build uses `-clib=default`. The default subtype writes a ROM image.

Newlib on this target: add `-clib=new` or `-clib=sdcc_iy`.

| Subtype | You get |
|---------|---------|
| `default` | A ROM image |
| `none` | No packaging |

## Floating point

From v2.5, `-lm` on a classic CPU library links math32 for that CPU. The names are `math32_8080`, `math32_8085`, `math32_vm1`, `math32_r2ka`, and `math32_r4k`. The 8080, 8085, and vm1 had no `-lm` library before v2.5. `--math-mbf32` selects the matching `mbf32_*` library. Try it when size or speed matters more than the IEEE format. There is no `math16_vm1` product. `-clib=r6k -lm` links `math32_r4k`. The r6k library suffix is `_r4k`. Rabbit `-lm` was math48 before v2.5. `--math48` still selects that 6-byte library. See [KR580VM1](kr580vm1) and [Rabbit](Platform---Rabbit).

## Examples

```text
zcc +z80 -vn hi.c -o hi -create-app
zcc +embedded -vn hi.c -o hi -create-app
```

The live flag lists are `zcc +z80 -h` and `zcc +embedded -h`.

## Related

- [Z180](Platform---Z180) · [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
