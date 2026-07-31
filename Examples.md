<!-- draft:verified -->

# Examples hub (verified recipes)

Worked paths that use the **source tree** as truth. Each recipe was smoke-tested on this tree’s tools (`z88dk` build id from `zcc` / `z88dk-appmake`: **25141-6b30e0885e-20260716**, date **2026-07-31**). Re-run on your install if versions differ.

**Rules**

1. Prefer the file under `examples/` (or the path given). Do not copy large programs into the wiki.
2. Set `PATH` and `ZCCCFG` first — [installation](installation).
3. Classic sources that `#include <features.h>` need a **classic** CLIB (not bare newlib).
4. For packaging details after `-create-app`, see [Load and run](Load-and-Run).
5. For disk APIs, see [Disk and files](Disk-and-Files).

## Recipe table

| # | Goal | Source | Command (from repo root or with full path) | Output (this tree) |
|---|------|--------|--------------------------------------------|--------------------|
| 1 | Hello, classic CP/M | `examples/console/world.c` | `zcc +cpm -vn examples/console/world.c -o world_cpm` | linked binary `world_cpm` |
| 2 | Hello, host test + ticks | same | `zcc +test -vn examples/console/world.c -o world_test` then `z88dk-ticks world_test` | runs; prints hello; ticks count |
| 3 | Hello, Spectrum tape | same | `zcc +zx -vn examples/console/world.c -o world_zx -create-app` | **`world_zx.tap`** (appmake **`+zx`**) |
| 4 | Hello, Next classic `.nex` | minimal C without `features.h` | `zcc +zxn -clib=classic -vn hi.c -o hi_zxn -create-app -subtype=nex` | **`hi_zxn.nex`** (appmake **`+zxn`**) |
| 5 | Hello, Next default newlib | same `hi.c` | `zcc +zxn -vn hi.c -o hi_zxnn -create-app -subtype=nex` | **`hi_zxnn.nex`** (cfg default **`-clib=sdcc_iy`**) |
| 6 | Hello, CP/M newlib | `hi.c` | `zcc +cpm -clib=sdcc_iy -vn hi.c -o hi_cpm_new` | `hi_cpm_new_CODE.bin` (and related) |
| 7 | CP/M `.COM` package | `hi.c` | `zcc +cpm -vn hi.c -o hi_app -create-app` | **`HI_APP.COM`** (subtype `default` → newext `.com`) |
| 8 | CP/M disc image | `hi.c` | `zcc +cpm -vn hi.c -o hi_dsk -create-app -subtype=kaypro84` | **`hi_dsk.dsk`** + `.com` (appmake **`+cpmdisk`**) |
| 9 | SMS ROM | `hi.c` | `zcc +sms -vn hi.c -o hi_sms -create-app` | **`hi_sms.sms`** (appmake **`+sms`**) |
| 10 | Spectrum graphics + math | `examples/graphics/coswave.c` | `zcc +zx -vn examples/graphics/coswave.c -o coswave -lm -create-app` | **`coswave.tap`** |
| 11 | RC2014 newlib hex | `hi.c` | `zcc +rc2014 -clib=new -vn hi.c -o hi_rc -create-app` | **`hi_rc.ihx`** / `.bin` (appmake **`+rom`**) |
| 12 | HBIOS newlib hex | `hi.c` | `zcc +hbios -clib=sdcc_iy -vn hi.c -o hi_hb -create-app` | **`hi_hb.ihx`** / `.bin` |

### Minimal `hi.c` (newlib-safe)

Use this when the classic `world.c` pulls `features.h`:

```c
#include <stdio.h>
int main(void)
{
    printf("Hello\n");
    return 0;
}
```

### Classic `world.c` note

`examples/console/world.c` includes `<features.h>` (classic). It is fine for `+cpm`, `+test`, `+zx`, classic `+sms`, etc. Prefer `hi.c` for newlib CLIBs.

## Target notes (do not mix)

| Target | Config | Do not confuse with |
|--------|--------|---------------------|
| `+zx` | `zx.cfg` | `+zxn` / Next |
| `+zxn` | `zxn.cfg` | `+zx` / 48/128 |
| `+cpm` | `cpm.cfg` | board `-subtype=cpm` on rc2014/yaz180/scz180 (different target) |
| `+rc2014` / `+hbios` | own cfgs | each other and `+cpm` |

Platform reference cards: [Platform](Platform), [CP/M](Platform---CPM), [ZX](Platform---Sinclair-ZX-Spectrum), [ZXN](Platform---ZX-Spectrum-Next-zxn), [RC2014](Platform---RC2014), [HBIOS](Platform---HBIOS), [SMS](Platform---SMS).

## More samples in the tree

| Area | Where |
|------|--------|
| Console / games / demos | `examples/` (hundreds of `.c` files) |
| Spectrum-specific | `examples/spectrum/` |
| Newlib driver / stdio notes | `libsrc/_DEVELOPMENT/EXAMPLES/z80/` |
| Old wiki example pages | still under wiki names such as [world](world), [coswave](coswave) — prefer **this hub** + tree; many old pages are unmaintained |

## Related

- [Getting started](Getting-Started)
- [Load and run](Load-and-Run)
- [Disk and files](Disk-and-Files)
- [Troubleshooting](Troubleshooting)
- [Tool — appmake](Tool---appmake)
- [Home](Home)
