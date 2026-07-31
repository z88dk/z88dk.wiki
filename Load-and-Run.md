<!-- draft:verified -->

# Load and run (after appmake)

How a successful **`zcc … -create-app`** turns into something you can load. Packaging is target-specific. Authoritative flags: **`zcc +<target> -h`**, the platform **reference card**, and **`z88dk-appmake +<form>`** (prints options for that form).

Overview of the tool: [Tool — appmake](Tool---appmake).

## Flow

```text
  .c / .asm  →  zcc (compile, assemble, link)  →  raw binary
                      │
                      └─ -create-app  →  appmake (-Cz from subtype)  →  .tap / .com / .nex / .ihx / .sms / .dsk …
```

Without **`-create-app`**, you often only get a linker binary (still useful for [ticks](Tool---ticks) on `+test`).

## What this tree produced (smoke, 2026-07-31)

| Target / recipe | Appmake form (via subtype) | Artefact | Typical next step |
|-----------------|----------------------------|----------|-------------------|
| `+zx … -create-app` | **`+zx`** | `.tap` | Fuse, ZEsarUX, or real tape load |
| `+zxn -subtype=nex -create-app` | **`+zxn --nex`** | `.nex` | CSpect, ZEsarUX, Next hardware |
| `+cpm … -create-app` (default subtype) | **newext** → `.com` | `.COM` | [ZXCC](https://www.seasip.info/Unix/Zxcc/), or copy to a CP/M disc |
| `+cpm -subtype=kaypro84 -create-app` | **`+cpmdisk`** | `.dsk` (+ `.com`) | Kaypro-capable emulator / tools |
| `+sms … -create-app` | **`+sms`** | `.sms` | SMS emulator (e.g. Emulicious, MAME) |
| `+rc2014 … -create-app` | **`+rom`** (ihex) | `.ihx` / `.bin` | ROM programmer, RC2014 loaders, hex tools |
| `+hbios … -create-app` | **`+rom`** (ihex) | `.ihx` / `.bin` | RomWBW / HBIOS load paths |

Full worked commands: [Examples](Examples).

## Per-target packaging notes

### `+zx` (Spectrum 48/128) — `zx.cfg`

| Subtype (examples) | Appmake idea | Output idea |
|--------------------|--------------|-------------|
| `default` | `+zx` | `.tap` |
| `wav` / `turbo` | `+zx` audio | cassette audio |
| `sna` | snapshot | `.sna` |
| `plus3` | `+zx --plus3` | +3 disc boot path |
| `dot` / `dotx` | `+zx --dot` | esxDOS DOT |
| `rom` / `if2` | `+rom` | cartridge/ROM style |

Direct: `z88dk-appmake +zx` (then see that form’s options).  
Platform: [Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum).

### `+zxn` (Spectrum Next) — `zxn.cfg` only

| Subtype (examples) | Appmake idea | Output idea |
|--------------------|--------------|-------------|
| `nex` | `+zxn --nex` | `.nex` |
| `sna` / `snx` | snapshots | emulator snapshots |
| `dot` / `dotn` / … | DOT / DOTN | NextOS / esxDOS commands |
| `bin` | raw bin packaging | `.bin` |

Do **not** use `+zx` appmake forms for Next.  
Platform: [ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn).

### `+cpm` — `cpm.cfg`

| Subtype | Appmake idea | Output idea |
|---------|--------------|-------------|
| `default` | `+newext` … `.com` | CP/M executable name |
| `kaypro84`, `cpc`, `pcw80`, … (many) | **`+cpmdisk -f <format>`** | emulator disc image (`.dsk`, `.imd`, …) |
| `none` | no package | linker output only |

List formats: `zcc +cpm -h` and `z88dk-appmake +cpmdisk -h`.  
Platform: [CP/M](Platform---CPM). Classic vs newlib is **`-clib`**, not the disc subtype name alone.

### `+sms` — `sms.cfg`

| Subtype | Output idea |
|---------|-------------|
| `default` | `.sms` via **`+sms`** |
| `gamegear` | `.gg` style extension / defines |

Platform: [SMS](Platform---SMS).

### `+rc2014` / `+hbios` / Z180 boards

Default packaging is usually **Intel hex / ROM** (`+rom`, often `--ihex`), not a Spectrum tape.  
Use the subtype table on [RC2014](Platform---RC2014), [HBIOS](Platform---HBIOS), [YAZ180](Platform---YAZ180), [SCZ180](Platform---SCZ180).

### `+test` (no machine image)

No appmake required for a quick run:

```text
zcc +test -vn examples/console/world.c -o world_test
z88dk-ticks world_test
```

## Direct appmake (when you already linked)

```text
z88dk-appmake +zx
z88dk-appmake +zxn
z88dk-appmake +cpmdisk -h
z88dk-appmake +rom
z88dk-appmake +sms
```

Pass the binary and form-specific options as that help text describes. Prefer **`zcc -create-app`** so `-Cz` from the cfg subtype stays consistent.

## Related

- [Examples](Examples)
- [Tool — appmake](Tool---appmake)
- [Tool — zcc](Tool---zcc)
- [Disk and files](Disk-and-Files)
- [Troubleshooting](Troubleshooting)
