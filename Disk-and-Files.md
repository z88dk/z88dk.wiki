<!-- draft:verified -->

# Disk and files

How file I/O is wired in z88dk. Three different stories — do not mix them casually.

| Stack | Typical select | API | Backend |
|-------|----------------|-----|---------|
| **A. Classic fcntl** | Classic CLIB on a target | `open` / `read` / `write` / `writebyte` … | Target FS library, or **ndos** stubs |
| **B. Newlib FCB (CP/M host)** | `+cpm -clib=new|sdcc_*` or board **`-subtype=cpm`** with newlib | unprefixed `open` / `read` / `write` | BDOS FCB |
| **C. FatFs** | Third-party via **`z88dk-lib`** | ChaN **`f_*`** | `disk_*` → hardware |

Detail and dual-stack rules: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs).

## A. Classic: ndos vs real FS

Classic `printf` → `fputc` can pull **`writebyte`**. That symbol comes from:

| Library | Role |
|---------|------|
| **`-lndos`** | Dummy fcntl (stubs). Enough for console-only programs |
| **`-lp3`**, **`-lesxdos`**, **`-lzxmdv`**, **`-lzxbasdrv`**, … | Real Spectrum-family backends (on **`+zx`**, not automatic on every target) |
| Target-specific libs | See the platform page |

Many classic CLIBs (including **`+zx` default/ansi**, **`+cpc`**, classic **`+zxn`**) link **`-lndos` by default**. Real drivers on the command line override stubs when search order is correct — [ZX Spectrum](Platform---Sinclair-ZX-Spectrum), [Troubleshooting](Troubleshooting).

Classic **`+cpm`** has real FCB file support in the classic library. Use **`-lndos`** only when you want to drop file support to save space (`CRT_OPEN_MAX=0` style workflows — [CP/M](Platform---CPM)).

## B. Newlib FCB (CP/M-style host files)

| Build | FCB `open`? |
|-------|-------------|
| `zcc +cpm -clib=new` / `sdcc_iy` | Yes (newlib CP/M) |
| `zcc +rc2014\|yaz180\|scz180 -subtype=cpm -clib=new` (etc.) | Yes (board CPM CRT + FCB bridge) |
| Bare ROM subtypes (`acia`, `uart`, `rom`, …) | No BDOS FCB |

```text
zcc +cpm -clib=sdcc_iy -vn app.c -o app
zcc +rc2014 -subtype=cpm -clib=new -vn app.c -o app -m
```

## C. FatFs (third-party)

FatFs is **not** in every base library. Install with **`z88dk-lib`**, then link.

### Verified on this tree (2026-07-31)

`z88dk-lib +<target>` listed installed packages including:

| Target | Seen installed (examples) |
|--------|---------------------------|
| **rc2014** | `ff`, `ff_ro`, `time`, … |
| **yaz180** | `ff`, `time`, … |
| **scz180** | `ff`, `diskio_sd`, `time`, … |
| **hbios** | `ff`, `diskio_hbios`, `time`, … |
| **cpm** | (other packages; not the full FatFs diskio set by default) |

List what **you** have:

```text
z88dk-lib +rc2014
z88dk-lib +hbios
```

### Install / link shapes (from tree docs + this page)

```text
# RC2014 — IDE diskio in target; add FatFs + time
z88dk-lib +rc2014 ff time
zcc +rc2014 -subtype=cpm -clib=new app.c -llib/rc2014/ff -llib/rc2014/time -o app -m

# SCZ180 — SD diskio package required
z88dk-lib +scz180 diskio_sd ff time
zcc +scz180 -subtype=cpm -clib=new app.c \
  -llib/scz180/ff -llib/scz180/diskio_sd -llib/scz180/time -o app -m

# HBIOS — FatFs only (no FCB dual-stack)
z88dk-lib +hbios diskio_hbios ff time
zcc +hbios -clib=new app.c \
  -llib/hbios/ff -llib/hbios/diskio_hbios -llib/hbios/time -o app -m
```

Headers after install look like `#include <lib/rc2014/ff.h>` (path per target). Full dual-stack sketch and CRT sizing notes: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs).

**Dry-run status:** package **listing** verified on this tree. Linking a full FatFs app still needs your hardware/media and a real `app.c`; use the recipes above as the link template.

## Appmake vs file I/O

| Concern | Tool |
|---------|------|
| Put a **program image** on a CP/M disc for an emulator | **appmake** / `-create-app -subtype=…` — [Load and run](Load-and-Run), [Examples](Examples) recipe 8 |
| Read/write files **from the running program** | fcntl / FCB / FatFs above — not appmake |

## Related

- [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs)
- [Tool — z88dk-lib](Tool---z88dk-lib)
- [Platform — CPM](Platform---CPM)
- [Troubleshooting](Troubleshooting)
- [Examples](Examples)
