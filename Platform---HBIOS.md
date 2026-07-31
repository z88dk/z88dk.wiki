<!--
  wiki-draft-status: verified
  audience: both
  phase: D
  verified-date: 2026-07-30
  truth: lib/config/hbios.cfg; target tree under libsrc
-->

# Platform — HBIOS

`+hbios` — configuration file `lib/config/hbios.cfg`.


## Purpose

RomWBW **HBIOS** API target. Useful when the firmware is HBIOS rather than a bare board CRT.

## CLIB recipes (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic `-lhbios_clib` |
| `new` | Newlib + sccz80 |
| `sdcc_ix` / `sdcc_iy` | Newlib + zsdcc |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `default` | startup=0, ROM/ihex |
| `none` | startup=256 |

## Example

```text
zcc +hbios -clib=sdcc_iy -vn hi.c -o hi -create-app
```

## Tree paths

- `lib/config/hbios.cfg`
- `libsrc/target/hbios/`


## Always verify

```text
zcc +hbios -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
