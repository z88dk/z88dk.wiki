<!-- draft:verified -->

# Platform — Z80 embedded (`+z80` / `+embedded`)

Two **separate** config files, both aimed at bare / custom boards (no full classic machine port):

| Target | Config |
|--------|--------|
| **`+z80`** | **`lib/config/z80.cfg`** |
| **`+embedded`** | **`lib/config/embedded.cfg`** |

Do not mix them with `+zx`, `+zxn`, or `+cpm`. Newlib CRT for both newlib recipes lives under **`libsrc/newlib/target/z80/`** (embedded reuses the z80 newlib CRT path in this tree).

## Reference card — `+z80` (`lib/config/z80.cfg`)

| Item | From `z80.cfg` |
|------|----------------|
| **OPTIONS defaults** | **`-clib=sdcc_iy`**, **`-subtype=default`**, define `__EMBEDDED_Z80` |
| **Classic CRT0** | `lib/target/z80/classic/z80_crt0` |
| **Classic CLIB** | `classic` → `-lz80_clib -lndos`; also `ixiy`, `8080`, `8085`, `vm1`, `r2ka`, `r4k`, `r6k`, `kc160` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lz80`, CRT **`libsrc/newlib/target/z80/z80_crt.asm.m4`** |
| **sdcc lib dir** | **`lib/clibs/sdcc_ix`** for both sdcc models |
| **Subtypes** | `none`; **`default`** → `-Cz+rom` |

Bare `zcc +z80 …` is **newlib**. Classic Z80: **`-clib=classic`**. Classic 8085: **`-clib=8085`**.

From v2.5, `-lm` on the classic CPU clibs links math32 for that CPU: `math32_8080`, `math32_8085`, `math32_vm1`, `math32_r2ka`, `math32_r4k`. `8080`, `8085`, and `vm1` had no `-lm` library before v2.5. `--math-mbf32` selects the matching `mbf32_*` library. Try it when size or speed matters more than the IEEE format. There is no `math16_vm1` product. `-clib=r6k -lm` links `math32_r4k`, because the r6k library suffix is `_r4k`. Rabbit `-lm` was math48 before v2.5; `--math48` still selects that 6-byte library. See [KR580VM1](kr580vm1) and [Rabbit](Platform---Rabbit).

## Reference card — `+embedded` (`lib/config/embedded.cfg`)

| Item | From `embedded.cfg` |
|------|---------------------|
| **OPTIONS defaults** | **`-clib=default`**, **`-subtype=default`**, defines `__EMBEDDED` / `__EMBEDDED_Z80` / `__Z80` |
| **Classic CRT0** | `lib/target/embedded/classic/embedded_crt0` |
| **Classic CLIB** | `default` → `-lembedded_clib -lndos` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → **`-lz80`** + same **`z80_crt.asm.m4`** as `+z80` newlib |
| **Subtypes** | `none`; **`default`** → `-Cz+rom` |

Bare `zcc +embedded …` is **classic default**. Newlib: pass **`-clib=new`** or **`sdcc_iy`**.

## Classic vs newlib (both targets)

| | Classic | Newlib |
|--|---------|--------|
| `+z80` select | `-clib=classic` (or CPU-specific classic clib) | default OPTIONS / `-clib=new` / `sdcc_*` |
| `+embedded` select | default OPTIONS / `-clib=default` | `-clib=new` / `sdcc_*` |
| Headers | `include/` | `include/_DEVELOPMENT/common/` |
| Host FS | none by default | none by default (wire drivers / FatFs yourself) |

## Example

```text
zcc +z80 -clib=new -vn hi.c -o hi
zcc +z80 -clib=classic -vn hi.c -o hi
zcc +embedded -clib=sdcc_iy -vn hi.c -o hi
zcc +embedded -vn hi.c -o hi
```

Also see [NewLib--Platform--Embedded](NewLib--Platform--Embedded).

## Always verify

```text
zcc +z80 -h
zcc +embedded -h
```

## Related

- [Z180](Platform---Z180) · [Newlib overview](Newlib-Overview) · [Platform](Platform) · [Tool — zcc](Tool---zcc)
