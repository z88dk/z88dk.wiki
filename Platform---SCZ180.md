<!--
  wiki-draft-status: verified
  audience: both
  phase: D
  verified-date: 2026-07-30
  truth: lib/config/scz180.cfg; target tree under libsrc
-->

# Platform — SCZ180

`+scz180` — configuration file `lib/config/scz180.cfg`.


## Purpose

SCZ180 board family. Newlib recipes also pull HBIOS-related search paths in the cfg.

## CLIB recipes (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic `-lscz180_clib` |
| `new` | Newlib + sccz80 |
| `sdcc_ix` / `sdcc_iy` | Newlib + zsdcc |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `rom` | startup=0 |
| `hbios` | startup=8 |
| `cpm` | startup=64 |
| `none` | startup=256 |

## Example

```text
zcc +scz180 -subtype=cpm -clib=new -vn hi.c -o hi -create-app
```

## Tree paths

- `lib/config/scz180.cfg`
- `libsrc/target/scz180/` (cfg also references `libsrc/target/hbios` on newlib lines)


## Always verify

```text
zcc +scz180 -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
