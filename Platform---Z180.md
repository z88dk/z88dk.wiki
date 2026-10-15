# Platform — Z180 (`+z180`)

This page is newlib for a generic embedded Z180. A bare `zcc +z180` build uses `-mz180` and `-clib=sdcc_iy`. The file you get is a ROM image.

Classic for this CPU: add `-clib=default`. There is no separate classic page.

Board ports have their own pages: [YAZ180](Platform---YAZ180) and [SCZ180](Platform---SCZ180).

## Subtypes

| Subtype | You get |
|---------|---------|
| `default` | A ROM image |
| `none` | No packaging |

`-clib=new` is the same newlib with sccz80.

## Floating point

From v2.5, `-lm` links `math32_z180`. That is true for the default newlib library and for classic `-clib=default`. Before v2.5, newlib `-lm` was the 48-bit library `m_z180`. `--math48` selects `m_z180` on newlib and `math48_z180` on classic. There is no genmath product for the Z180. Use those Z180 libraries on a `-mz180` build. The plain Z80 `math32` and `math48` libraries are a different CPU product.

## Delay

`z180_delay_tstate` waits at least 115 states. The count includes the call and the return. `z180_delay_ms` waits for the number of milliseconds you pass. One millisecond is the CPU clock divided by 1000. On classic, `cpu_delay_tstate` and `cpu_delay_ms` call these routines.

## Example

```text
zcc +z180 -vn hi.c -o hi -create-app
```

The live flag list is `zcc +z180 -h`.

## Related

- [YAZ180](Platform---YAZ180) · [SCZ180](Platform---SCZ180) · [Z80 embedded](Platform---Z80-Embedded)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
