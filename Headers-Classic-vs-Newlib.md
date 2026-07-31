<!--
  wiki-draft-status: verified
  audience: both
  phase: A/C
  verified-date: 2026-07-30
  truth: include/, include/_DEVELOPMENT/, lib/config CLIB -isystem lines
-->

# Headers: classic and newlib

z88dk ships **two** header trees. They are not interchangeable. The CLIB recipe on the `zcc` line picks which tree the preprocessor sees.

## Two trees

| World | Primary headers | Typical select |
|-------|-----------------|----------------|
| **Classic** | `include/*.h`, `include/arch/…` | Default CLIB on most targets |
| **Newlib** | `include/_DEVELOPMENT/common/*.h` | `-clib=new`, `-clib=sdcc_ix`, `-clib=sdcc_iy` |

Also present:

| Path | Role |
|------|------|
| `include/_DEVELOPMENT/proto/` | Prototype / m4 sources used to generate common headers for some packages |
| `include/lib/<target>/` | Third-party classic packages (`z88dk-lib`) |
| `include/_DEVELOPMENT/{proto,common}/lib/<target>/` | Third-party newlib packages |

## How zcc sets include paths

Open `lib/config/<target>.cfg` and read the **CLIB** line you use.

Classic example pattern:

- `-I…/include/arch/<machine>` and system includes under `include/`

Newlib example pattern (from live configs such as `zx.cfg`, `rc2014.cfg`):

- `-isystem…/include/_DEVELOPMENT/common`
- `-D__Z88DK_NEWLIB`
- `-nostdlib` with explicit `-l` target library and CRT m4 path

Do not assume a flag works on every target. The cfg is the truth for that `+target`.

## Same name, different file

Both of these exist:

- `include/stdio.h` — classic
- `include/_DEVELOPMENT/common/stdio.h` — newlib

`#include <stdio.h>` resolves to **whichever tree** the CLIB put on the include path. Mixing object files that were compiled against different stdio implementations is a common link failure.

## Library usage follow-up

| Task | Open |
|------|------|
| Classic API | `include/<header>.h` then matching code under `libsrc/` |
| Classic machine extras | `include/arch/…` |
| Newlib API | `include/_DEVELOPMENT/common/<header>.h` |
| Newlib target CRT / drivers | `libsrc/target/<name>/` or `libsrc/newlib/target/<name>/` (layout varies; follow the cfg `crt0=` path) |
| Installed third-party lib | paths from `z88dk-lib` help / README |

## Practical rules

1. Classic examples live under `examples/`. Newlib examples live under `libsrc/_DEVELOPMENT/EXAMPLES`.
2. Classic-only headers (for example some `features.h` uses) fail under newlib CLIB. See [Getting started](Getting-Started).
3. For API wiki pages under `libraries/headers/` and `libraries/api/`, treat the page as **one world** unless it says both.
4. When docs disagree, open the header that your compile line actually includes (`zcc +target -v` shows the preprocessor `-I` / `-isystem` flags).

## Related

- [Classic-Overview](Classic-Overview)
- [Newlib overview](Newlib-Overview)
- [Introduction](Introduction) (existing newlib intro)
- [Header-Files](Header-Files)
- [Header-Listing](Header-Listing)
- [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs)
- [Tool — z88dk-lib](Tool---z88dk-lib)
