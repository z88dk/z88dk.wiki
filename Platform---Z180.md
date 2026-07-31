<!--
  wiki-draft-status: verified
  audience: both
  phase: D
  verified-date: 2026-07-30
  truth: lib/config/z180.cfg; target tree under libsrc
-->

# Platform — Z180

`+z180` — configuration file `lib/config/z180.cfg`.


## Purpose

Generic **Z180** target. Classic default CLIB plus newlib recipes for bare or custom boards.

## CLIB recipes (from cfg)

| CLIB | Role |
|------|------|
| `default` | Classic `-lz180_clib` |
| `new` | Newlib + sccz80 |
| `sdcc_ix` / `sdcc_iy` | Newlib + zsdcc |

## Subtypes (from cfg)

| Subtype | Notes |
|---------|--------|
| `none` | |
| `default` | `-Cz+rom` |

## Example

```text
zcc +z180 -clib=new -vn hi.c -o hi -create-app
```

## Tree paths

- `lib/config/z180.cfg`
- Newlib CRT path in cfg: `libsrc/newlib/target/z180/`


## Always verify

```text
zcc +z180 -h
```

That prints the **current** `-clib` and `-subtype` lists for this install.

## Related

- [Platform](Platform) index
- [Newlib overview](Newlib-Overview)
- [Getting started](Getting-Started)
- [Tool — zcc](Tool---zcc)
