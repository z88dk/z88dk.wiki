<!-- draft:verified -->

# Platform — ZX Spectrum Next (`+zxn`)

Config: **`lib/config/zxn.cfg`**. This page is the **flag-oriented** summary. Narrative, gencon modes, and classic graphics: [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next).

## Defaults (important)

From `zxn.cfg` **OPTIONS**:

| Option | Default |
|--------|---------|
| CPU | **`-mz80n`** |
| CLIB | **`sdcc_iy`** (newlib + zsdcc, reserve IY) |
| SUBTYPE | **`default`** → appmake `+zxn` |

So a bare `zcc +zxn …` build is **newlib**, not classic. For classic Next work pass **`-clib=classic`**.

## CLIB choices

| CLIB | World | Compiler |
|------|--------|----------|
| `classic` | classic (`zxn_clib`, z80n crt0, **`-lndos`** default) | sccz80 (default for that clib) |
| `new` | newlib | sccz80 |
| `sdcc_ix` | newlib | zsdcc |
| `sdcc_iy` | newlib | zsdcc + `--reserve-regs-iy` (**cfg default**) |

Library product path for both sdcc models is typically under `lib/clibs/sdcc_ix/` (same pattern as other newlib targets).

## Subtypes

| Subtype | Role |
|---------|------|
| `default` / `zxn` / `tap` | Next packaging via `+zxn` (tap-oriented paths as configured) |
| `bin` | Binary packaging |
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
