# Platform — YAZ180 (`+yaz180`)

This page is newlib for the YAZ180 board. A bare `zcc +yaz180` build uses `-mz180`, `-clib=sdcc_iy`, and subtype `app`. The file you get is an Intel hex image.

Classic for this board: add `-clib=default`. There is no separate classic page.

Other Z180 targets: [Z180](Platform---Z180), [SCZ180](Platform---SCZ180), [HBIOS](Platform---HBIOS).

## Subtypes

| Subtype | You get |
|---------|---------|
| `app` | An application hex image (the default) |
| `rom` | A ROM hex image, with a code fence at `0xC000` |
| `cpm` | A CP/M-style hex image on this board |
| `none` | Intel hex, with no extra startup |

## Floating point

From v2.5, `-lm` links `math32_z180` on the default newlib library and on classic `-clib=default`. Before v2.5, newlib `-lm` was `m_z180`. `--math48` selects `m_z180` on newlib and `math48_z180` on classic.

## Examples

```text
zcc +yaz180 -vn hi.c -o hi -create-app
zcc +yaz180 -subtype=cpm -vn hi.c -o hi -create-app
```

The live flag list is `zcc +yaz180 -h`.

## Related

- [SCZ180](Platform---SCZ180) · [HBIOS](Platform---HBIOS) · [Z180](Platform---Z180)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
