<!--
  wiki-draft-status: verified
  audience: both
  phase: D
  verified-date: 2026-07-30
  truth: lib/config/yaz180.cfg; target tree under libsrc
-->

# Platform — YAZ180

`+yaz180` — configuration file `lib/config/yaz180.cfg`.


## Purpose

YAZ180 (Z180) board target with classic default CLIB and newlib recipes.

## CLIB recipes (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic `-lyaz180_clib` |
| `new` | Newlib + sccz80 |
| `sdcc_ix` / `sdcc_iy` | Newlib + zsdcc |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `rom` | startup=0, ROM fence options in appmake line |
| `app` | startup=16 |
| `cpm` | startup=64 |
| `none` | startup=256 |

## Example

```text
zcc +yaz180 -subtype=cpm -clib=sdcc_iy -vn hi.c -o hi -create-app
```

## Tree paths

- `lib/config/yaz180.cfg`
- `libsrc/target/yaz180/`


## Always verify

```text
zcc +yaz180 -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
