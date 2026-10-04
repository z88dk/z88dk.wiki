# Platform — SCZ180 (`+scz180`)

This page is newlib for the SCZ180 board. A bare `zcc +scz180` build uses `-mz180`, `-clib=sdcc_iy`, and subtype `hbios`. The file you get is an Intel hex image.

Classic for this board: add `-clib=default`. There is no separate classic page.

RomWBW HBIOS is [HBIOS](Platform---HBIOS). The generic CPU target is [Z180](Platform---Z180). The other board port is [YAZ180](Platform---YAZ180).

## Subtypes

| Subtype | You get |
|---------|---------|
| `hbios` | An HBIOS hex image (the default) |
| `rom` | A ROM hex image |
| `cpm` | A CP/M-style hex image on this board |
| `none` | Intel hex, with no extra startup |

## Floating point

From v2.5, `-lm` links `math32_z180` on the default newlib library and on classic `-clib=default`. Before v2.5, newlib `-lm` was `m_z180`. `--math48` selects `m_z180` on newlib and `math48_z180` on classic.

## Examples

```text
zcc +scz180 -vn hi.c -o hi -create-app
zcc +scz180 -subtype=cpm -vn hi.c -o hi -create-app
```

The live flag list is `zcc +scz180 -h`.

## Related

- [YAZ180](Platform---YAZ180) · [HBIOS](Platform---HBIOS) · [Z180](Platform---Z180)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
