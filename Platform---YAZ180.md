<!-- draft:verified -->

# Platform — YAZ180 (`+yaz180`)

Config: **`lib/config/yaz180.cfg`**. YAZ180 (Z180) board — **separate** from `+scz180`, bare `+z180`, and `+hbios`.

## Reference card (`lib/config/yaz180.cfg`)

| Item | From `yaz180.cfg` |
|------|-------------------|
| **Target** | `+yaz180` |
| **OPTIONS defaults** | **`-mz180`**, **`-clib=sdcc_iy`**, **`-subtype=app`**, defines `__YAZ180` / `__Z180` |
| **Classic CRT0** | `lib/yaz180_crt0` |
| **Classic CLIB** | `default` → `-lyaz180_clib -lndos` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lyaz180`, CRT **`libsrc/target/yaz180/yaz180_crt.asm.m4`** |
| **sdcc lib dir** | **`lib/clibs/sdcc_ix`** for both sdcc models |
| **Subtypes** | `rom` (startup=0, code-fence in appmake), **`app`** (16, **default**), `cpm` (64), `none` (256); **`+rom`** / ihex |
| **Tree** | `libsrc/target/yaz180/` |

Bare `zcc +yaz180 …` is **newlib** + **subtype=app**. Classic: **`-clib=default`**.

From v2.5, `-lm` links `math32_z180` for both that newlib default and classic `-clib=default`. Before v2.5, newlib `-lm` was `m_z180`. `--math48` still selects `m_z180` on newlib and `math48_z180` on classic.

## Classic vs newlib

| | Classic | Newlib |
|--|---------|--------|
| Select | `-clib=default` | default OPTIONS / `-clib=new` / `sdcc_*` |
| Link | `-lyaz180_clib` | `-lyaz180` |

## Example

```text
zcc +yaz180 -subtype=cpm -clib=sdcc_iy -vn hi.c -o hi -create-app
zcc +yaz180 -clib=default -vn hi.c -o hi -create-app
```

## Always verify

```text
zcc +yaz180 -h
```

## Related

- [SCZ180](Platform---SCZ180) · [HBIOS](Platform---HBIOS) · [Z180](Platform---Z180)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
