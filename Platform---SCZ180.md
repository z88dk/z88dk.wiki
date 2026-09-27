<!-- draft:verified -->

# Platform — SCZ180 (`+scz180`)

Config: **`lib/config/scz180.cfg`**. SCZ180 board family — **separate** from `+yaz180`, `+z180`, and `+hbios`.

## Reference card (`lib/config/scz180.cfg`)

| Item | From `scz180.cfg` |
|------|-------------------|
| **Target** | `+scz180` |
| **OPTIONS defaults** | **`-mz180`**, **`-clib=sdcc_iy`**, **`-subtype=hbios`**, defines `__SCZ180` / `__Z180` |
| **Classic CRT0** | `lib/scz180_crt0` |
| **Classic CLIB** | `default` → `-lscz180_clib -lndos` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lscz180`, CRT **`libsrc/target/scz180/scz180_crt.asm.m4`** |
| **Newlib search paths** | Also `-Cm` for `libsrc/target/hbios`, `libsrc/newlib`, `libsrc` (HBIOS-related pieces) |
| **sdcc lib dir** | **`lib/clibs/sdcc_ix`** for both sdcc models |
| **Subtypes** | `rom` (startup=0), **`hbios`** (8, **default**), `cpm` (64), `none` (256); appmake **`+rom`** / ihex |
| **Tree** | `libsrc/target/scz180/` (+ hbios paths on newlib lines) |

Bare `zcc +scz180 …` is **newlib** + **subtype=hbios**. Classic: **`-clib=default`**.

From v2.5, `-lm` links `math32_z180` for both that newlib default and classic `-clib=default`. Before v2.5, newlib `-lm` was `m_z180`. `--math48` still selects `m_z180` on newlib and `math48_z180` on classic.

## Classic vs newlib

| | Classic | Newlib |
|--|---------|--------|
| Select | `-clib=default` | default OPTIONS / `-clib=new` / `sdcc_*` |
| Link | `-lscz180_clib` | `-lscz180` |

## Example

```text
zcc +scz180 -subtype=cpm -clib=new -vn hi.c -o hi -create-app
zcc +scz180 -clib=default -vn hi.c -o hi -create-app
```

## Always verify

```text
zcc +scz180 -h
```

## Related

- [YAZ180](Platform---YAZ180) · [HBIOS](Platform---HBIOS) · [Z180](Platform---Z180) (other configs)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
