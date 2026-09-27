<!-- draft:verified -->

# Platform — ZX Spectrum Next (`+zxn`)

Config: **`lib/config/zxn.cfg`**. This page is the **flag-oriented** summary for the **Next** target only. Narrative, gencon modes, and classic graphics: [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next).

## Not the 48/128 Spectrum (`+zx`)

| | **This page: Spectrum Next** | **48/128 Spectrum** |
|--|------------------------------|---------------------|
| `zcc` target | **`+zxn`** | **`+zx`** |
| Config | **`lib/config/zxn.cfg`** | **`lib/config/zx.cfg`** |
| Default CPU | **`-mz80n`** | Z80 (no forced `-mz80n` in zx OPTIONS) |
| Default CLIB | newlib **`sdcc_iy`** | classic **`default`** |
| Classic select | **`-clib=classic`** (name differs from zx) | omit or `-clib=default` / `ansi` |
| Appmake | **`+zxn`** (`-Cz+zxn`, `--nex`, …) | **`+zx`** (`-Cz+zx`, no Next `.nex`) |

Do **not** use `+zx` recipes, `zx_clib`, or Spectrum-only subtypes as if they applied to Next. 48/128 page: [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum).

## Reference card (`lib/config/zxn.cfg`)

| Item | From `zxn.cfg` |
|------|----------------|
| **Target** | `+zxn` |
| **OPTIONS defaults** | **`-mz80n`**, **`-clib=sdcc_iy`**, **`-subtype=default`**, defines `__ZXNEXT` / `__Z80N` |
| **Classic CRT0** (when classic) | `lib/target/zxn/classic/zxn_crt0`; startuplib **`z80n_crt0`**; libs under `lib/clibs/z80n` and `z80` |
| **Classic CLIB** | `classic` → `-lzxn_clib.lib -lndos --hardware-keyboard` |
| **Newlib CLIB** | `new` / `sdcc_ix` / `sdcc_iy` → `-lzxn`, CRT **`libsrc/newlib/target/zxn/zxn_crt.asm.m4`**, includes `include/_DEVELOPMENT/common/` |
| **sdcc library dir** | both `sdcc_ix` and `sdcc_iy` use **`lib/clibs/sdcc_ix`** (IY is a compiler reserve; same pattern as other targets) |
| **Math** | `-lm` is math32 (`math32_z80n` on this CPU). Classic `-lmz` links `mzx` (`Z88MATHLIB` in `zxn.cfg`). The default CLIB is newlib, so a bare `+zxn -lm` is newlib math32, not `mzx` |
| **Key optional `-l`** | classic disk: often **`-lesxdos`** (ndos is stub-only); do not assume `+zx`’s `-lp3` story without checking Next OS |
| **Appmake** | subtypes use **`-Cz+zxn`** / `--nex` / `--snx` / `--dot` / `--dotn` — not `+zx` |

Tree paths for this target only: `libsrc/target/zxn/`, `libsrc/newlib/target/zxn/`, examples under `examples/zxn/`.

## Defaults (important)

From `zxn.cfg` **OPTIONS**:

| Option | Default |
|--------|---------|
| CPU | **`-mz80n`** |
| CLIB | **`sdcc_iy`** (newlib + zsdcc, reserve IY) |
| SUBTYPE | **`default`** → appmake **`+zxn`** |

So a bare `zcc +zxn …` build is **newlib**, not classic. For classic Next work pass **`-clib=classic`**.

## CLIB choices

| CLIB | World | Compiler |
|------|--------|----------|
| `classic` | classic (`zxn_clib`, z80n crt0, **`-lndos`** default) | sccz80 (default for that clib) |
| `new` | newlib | sccz80 |
| `sdcc_ix` | newlib | zsdcc |
| `sdcc_iy` | newlib | zsdcc + `--reserve-regs-iy` (**cfg default**) |

## Subtypes

| Subtype | Role (from `zxn.cfg`) |
|---------|------|
| `default` / `zxn` / `tap` | Next packaging via **`+zxn`** |
| `bin` | Binary packaging (`+zxn --bin`) |
| `sna` / `snx` | Snapshots |
| `nex` | `.nex` for NextOS / emulators |
| `dot` / `dotx` | esxDOS DOT (`startupoffset` 0x100 / 0x200) |
| `dot-n` / `dotx-n` / `dotn` / `dotn-n` | DOT / DOTN with NextOS defines |
| `none` | No subtype packaging |

Confirm with:

```text
zcc +zxn -h
```

## Example recipes

Classic NEX (matches the narrative page; `-lndos` is default for classic):

```text
zcc +zxn -clib=classic -create-app -subtype=nex prog.c
```

Newlib NEX (cfg default compiler model):

```text
zcc +zxn -subtype=nex -create-app prog.c
```

DOT command (classic):

```text
zcc +zxn -clib=classic -create-app -subtype=dot -o prog prog.c
```

## Related

* [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) — classic features and screen modes
* [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum) — 48/128 classic `+zx`
* [Newlib overview](Newlib-Overview) · [Compilers](Compilers)
* [Tool — zcc](Tool---zcc) · [Tool — appmake](Tool---appmake)
* Examples: `examples/zxn/` (classic layer2 sprites, etc.)
