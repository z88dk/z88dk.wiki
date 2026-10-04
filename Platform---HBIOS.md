# Platform — HBIOS (`+hbios`)

This page is newlib for RomWBW HBIOS. A bare `zcc +hbios` build uses `-clib=sdcc_iy` and writes an Intel hex ROM image.

Classic for this machine: add `-clib=default`. There is no separate classic page.

## Example

```text
zcc +hbios -vn hi.c -o hi -create-app
```

The live flag list is `zcc +hbios -h`.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Platform — SCZ180](Platform---SCZ180) / [YAZ180](Platform---YAZ180)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
