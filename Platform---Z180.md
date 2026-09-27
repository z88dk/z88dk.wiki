<!-- draft:verified -->

# Platform — Z180 (`+z180`)

Config: **`lib/config/z180.cfg`**. Generic **embedded Z180** — **not** YAZ180/SCZ180 board ports (`+yaz180` / `+scz180` have their own cfgs).

## Reference card (`lib/config/z180.cfg`)

| Item | From `z180.cfg` |
|------|-----------------|
| **Target** | `+z180` |
| **OPTIONS defaults** | **`-mz180`**, **`-clib=sdcc_iy`**, **`-subtype=default`**, defines `__EMBEDDED_Z180` / `__Z180` |
| **Classic CRT0** | `lib/z180_crt0` |
| **Classic CLIB** | `default` → `-lz180_clib -lndos` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lz180`, CRT **`libsrc/newlib/target/z180/z180_crt.asm.m4`** |
| **sdcc lib dir** | **`lib/clibs/sdcc_ix`** for both sdcc models |
| **Subtypes** | `none`; **`default`** → `-Cz+rom` |
| **Tree** | newlib under `libsrc/newlib/target/z180/` |

Bare `zcc +z180 …` is **newlib**. Classic: **`-clib=default`**.

From v2.5, `-lm` links `math32_z180` on both the default newlib CLIB and classic `-clib=default`. Before v2.5, newlib `-lm` was the 48-bit library `m_z180`. `--math48` still selects that library on newlib, and `math48_z180` on classic. There is no genmath product for Z180. Do not link the plain Z80 `math32` or `math48` library into a `-mz180` build.

## Classic vs newlib

| | Classic | Newlib |
|--|---------|--------|
| Select | `-clib=default` | default OPTIONS / `-clib=new` / `sdcc_*` |
| Link | `-lz180_clib` | `-lz180` |
| CRT path | classic crt0 | `z180_crt.asm.m4` under **newlib/target/z180** (not `libsrc/target/yaz180`) |

## Example

```text
zcc +z180 -clib=new -vn hi.c -o hi -create-app
zcc +z180 -clib=default -vn hi.c -o hi -create-app
```

## Always verify

```text
zcc +z180 -h
```

## Related

- [YAZ180](Platform---YAZ180) · [SCZ180](Platform---SCZ180) · [Z80 embedded](Platform---Z80-Embedded)
- [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
