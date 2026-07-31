<!-- draft:verified -->

# Getting started

This page gets you from an installed z88dk to one working binary. Install first: [installation](installation).

## What you need in the environment

| Variable | Meaning |
|----------|---------|
| `PATH` | Must include `z88dk/bin` so `zcc` runs |
| `ZCCCFG` | Must point at `z88dk/lib/config` |

Check:

```text
zcc
```

You should see the zcc banner and a note that a target is required (`+file` or `-target=`).

## The compile line model

```text
zcc +<target> [options] <files>
```

| Piece | Role |
|-------|------|
| `+target` | Machine or OS recipe (`+cpm`, `+zx`, `+rc2014`, …). Loads `lib/config/<target>.cfg` |
| options | Compiler, library, output, pragmas |
| files | `.c`, `.asm`, `.o`, or `@list.lst` |

Common options for first programs:

| Option | Meaning |
|--------|---------|
| `-vn` | Quiet (no command dump). Use `-v` when you debug the tool chain |
| `-o name` | Base name for linker output |
| `-create-app` | Run **appmake** to build tape/disk/ROM/hex forms for the target |
| `-clib=…` | Select library / compiler recipe from the target cfg |
| `-compiler=…` | Force compiler (`sccz80`, `sdcc`, `80cc`, …) |
| `-m` / map | `-m` generates a map file (see `zcc +target -h`) |

Full option list: [Tool — zcc](Tool---zcc). Run `zcc +<target> -h` for this build.

## Classic library: first program

Classic is the default for most targets. Headers live under `include/`.

### 1. Source

Use the tree example `examples/console/world.c`, or this minimal file:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello world\n");
    return 0;
}
```

### 2. Compile for CP/M (verified)

```text
zcc +cpm -vn examples/console/world.c -o world
```

This uses **sccz80** and the classic CP/M library. You get a binary named `world` (or target-specific companions depending on subtype).

### 3. Compile for the host test target (verified)

```text
zcc +test -vn examples/console/world.c -o world_test
```

`+test` is useful with [ticks](Tool---ticks) for cycle timing later.

### 4. Build a loadable app image

When the target supports it:

```text
zcc +cpm -vn hi.c -o hi -create-app
```

`-create-app` calls **z88dk-appmake**. See [Tool — appmake](Tool---appmake).

## Newlib: first program

Newlib is selected with `-clib=new`, `-clib=sdcc_ix`, or `-clib=sdcc_iy` on targets that define those CLIBs.

Use a C source that does **not** rely on classic-only headers such as `features.h`.

```c
#include <stdio.h>
int main(void) {
    printf("Hello\n");
    return 0;
}
```

### sccz80 + newlib on CP/M (verified)

```text
zcc +cpm -clib=new -vn hi.c -o hi_new
```

Output includes `hi_new_CODE.bin` in this tree.

### zsdcc + newlib on CP/M (verified)

```text
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi_sdcc
```

Output includes `hi_sdcc_CODE.bin`.

## Choose a target

| Goal | Start with |
|------|------------|
| Generic CP/M binary | `+cpm` |
| Spectrum (classic) | `+zx` — see [Platform — Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) |
| RC2014 / RomWBW hardware | `+rc2014`, `+hbios` — [Platform — RC2014](Platform---RC2014), [external RC2014 guide](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK) |
| Bare Z80 | `+z80` / embedded — [Platform — Z80 embedded](Platform---Z80-Embedded) |

Platform index: [Platform](Platform).

## Choose a compiler

See [Which C compiler?](Compilers). Short form:

- Default classic → **sccz80**
- Newlib Z80 optimising → **`-clib=sdcc_iy`**
- Alternate small-C → **`-compiler=80cc`**

## Common next steps

1. Copy a verified line from [Examples](Examples).
2. Package and load: [Load and run](Load-and-Run).
3. Read [Classic-Overview](Classic-Overview) or [Newlib overview](Newlib-Overview).
4. Open your platform page under [Platform](Platform).
5. File I/O: [Disk and files](Disk-and-Files).
6. Tool map: [tools](tools).

## Troubleshooting

Short table here; full page: [Troubleshooting](Troubleshooting).

| Symptom | Check |
|---------|--------|
| `zcc` not found | `PATH` includes `…/z88dk/bin` |
| Config / target errors | `ZCCCFG` points at `…/z88dk/lib/config` |
| `features.h` not found with `-clib=sdcc_*` or `-clib=new` | Classic example with newlib. Use classic CLIB or drop classic-only includes |
| Undefined `writebyte` / fcntl | Need **ndos** or a real FS library — [Disk and files](Disk-and-Files) |
| Undefined symbols at link | Wrong `-clib`, missing `-l`, or incomplete library build |
| Need to see every tool step | Use `-v` instead of `-vn` |

## Related

- [installation](installation)
- [Examples](Examples)
- [Glossary](Glossary)
- [Load and run](Load-and-Run)
- [Troubleshooting](Troubleshooting)
- [Compilers](Compilers)
- [Tool — zcc](Tool---zcc)
- [Headers: classic and newlib](Headers-Classic-vs-Newlib)
- [Home](Home)
