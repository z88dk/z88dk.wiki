<!-- draft:verified -->

# Troubleshooting

Short fixes for common z88dk failures. Tree and live tools win over old forum posts.

## Environment

| Symptom | Check |
|---------|--------|
| `zcc: command not found` | `PATH` includes `z88dk/bin` — [installation](installation) |
| Cannot open target / config | `ZCCCFG` points at `z88dk/lib/config` |
| Stale behaviour after git pull | Rebuild tools/libs; open a **new** shell |

```text
zcc
zcc +cpm -h
```

## Classic vs newlib

| Symptom | Cause | Fix |
|---------|--------|-----|
| `features.h: No such file` | Classic example with newlib CLIB | Use classic CLIB, or drop classic-only includes — [Headers](Headers-Classic-vs-Newlib) |
| Odd missing libc symbols | Mixed worlds in one link | One CLIB for the whole program |
| “I used `-subtype=new` for CP/M newlib” | **Wrong** — subtypes are packaging | Use **`-clib=new`** / `sdcc_iy` — [CP/M](Platform---CPM) |

## Link errors (undefined symbols)

| Symbol / message | Likely cause | Fix |
|------------------|--------------|-----|
| `writebyte` (classic stdio) | No fcntl provider | Default **`-lndos`** on many classic CLIBs (`+zx`, `+cpc`, …). Or link a real FS lib: `-lp3`, `-lesxdos`, … — [Disk and files](Disk-and-Files) |
| Other `open` / `readbyte` stubs | Same family | Same as above; prefer **one** FS backend |
| `_stdout` (newlib SMS, etc.) | CRT / driver not instantiated for bare printf | Use target newlib examples or classic `+sms`; see [SMS](Platform---SMS) caveat |
| Missing maths | No float library | `-lm`, `--math32`, target math lib — [Compilers](Compilers) / maths pages |
| Wrong CPU objects | Linked `.o` built for another `-m` | Rebuild all objects with the same CPU |

**Link order:** user `-l` libraries are searched before default CLIB extras. Put **real** FS libs on the command line; do not put **`-lndos` before** a real driver if you want disk I/O.

## Target confusion

| Mistake | Reality |
|---------|---------|
| `+zx` recipes on Next | Use **`+zxn`** and `zxn.cfg` |
| `+zxn` defaults to classic | Default is **newlib `sdcc_iy`**; classic needs **`-clib=classic`** |
| `+cpm -subtype=cpm` on RC2014 | Host CP/M is **`+cpm`**. Board CP/M CRT is **`+rc2014 -subtype=cpm`** (different cfg) |

## Compiler / build

| Symptom | Fix |
|---------|------|
| Need to see every tool step | Use **`-v`**, not `-vn` |
| zsdcc missing | Build with `BUILD_SDCC=1` — [installation](installation) |
| Want map / symbols | `zcc … -m`; inspect with [z80nm](Tool---z80nm) |

## Appmake / packaging

| Symptom | Fix |
|---------|------|
| No `.tap` / `.com` / `.nex` | Add **`-create-app`** and a suitable **`-subtype=`** |
| Wrong package type | Check target cfg subtype → `-Cz+…` — [Load and run](Load-and-Run) |
| Direct appmake options | `z88dk-appmake +<form>` alone prints that form’s flags — [Tool — appmake](Tool---appmake) |

## File I/O / FatFs

| Symptom | Fix |
|---------|------|
| Undefined `disk_*` | Install/link diskio package — [Disk and files](Disk-and-Files) |
| Undefined time helpers for FatFs | Link `time` (`-llib/…/time`) |
| `open` vs `f_*` confusion | Two stacks — see dual-stack rules on the same page |

## Still stuck

1. `zcc +<target> -h` and the platform [reference card](Platform).  
2. Reproduce with `-v` and a minimal file from [Examples](Examples).  
3. Search issues: https://github.com/z88dk/z88dk/issues  

## Related

- [Examples](Examples) · [Getting started](Getting-Started) · [Glossary](Glossary) · [Home](Home)
