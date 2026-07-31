<!-- draft:verified -->

# Platform — HBIOS (`+hbios`)

Config: **`lib/config/hbios.cfg`**. RomWBW **HBIOS** API target (not the same as bare `+z80` / board-specific targets).

## Reference card (`lib/config/hbios.cfg`)

| Item | From `hbios.cfg` |
|------|------------------|
| **Target** | `+hbios` |
| **OPTIONS defaults** | **`-mz80`**, **`-clib=sdcc_iy`**, **`-subtype=default`**, defines `__HBIOS` / `__Z80` |
| **Classic CRT0** | `lib/hbios_crt0` (cfg note: classic not the primary story) |
| **Classic CLIB** | `default` → `-lhbios_clib -lndos` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lhbios`, CRT **`libsrc/target/hbios/hbios_crt.asm.m4`**, includes `include/_DEVELOPMENT/common/` |
| **sdcc lib dir** | `sdcc_ix` and `sdcc_iy` both use **`lib/clibs/sdcc_ix`** |
| **Subtypes** | `default` → startup=0, `-Cz"+rom --warn --ihex"`; `none` → startup=256, same appmake family |
| **Appmake** | ROM / Intel hex via **`+rom`**, not Spectrum `+zx` / Next `+zxn` |
| **Tree** | `libsrc/target/hbios/` |

Bare `zcc +hbios …` is **newlib** (`sdcc_iy`). For classic pass **`-clib=default`**.

## Classic vs newlib

| | Classic | Newlib |
|--|---------|--------|
| Select | `-clib=default` | default OPTIONS, or `-clib=new` / `sdcc_ix` / `sdcc_iy` |
| Headers | classic `include/` path via classic clib | `include/_DEVELOPMENT/common/` |
| Link | `-lhbios_clib` | `-lhbios` |

## Example

```text
zcc +hbios -clib=sdcc_iy -vn hi.c -o hi -create-app
zcc +hbios -clib=default -vn hi.c -o hi -create-app
```

## Always verify

```text
zcc +hbios -h
```

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Platform — SCZ180](Platform---SCZ180) / [YAZ180](Platform---YAZ180) (other Z180/HBIOS-family boards; **separate** cfgs)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
