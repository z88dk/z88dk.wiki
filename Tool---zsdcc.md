<!--
  wiki-draft-status: verified
  audience: experienced
  phase: B
  verified-date: 2026-07-30
  truth: src/zsdcc, lib/config CLIB sdcc_*, README
-->

# Tool — z88dk-zsdcc

Patched **SDCC** used by z88dk. You rarely call this binary by hand. Select it through zcc CLIB recipes.

## Select via zcc

| Flag | Meaning |
|------|---------|
| `-clib=sdcc_iy` | Preferred on many targets; adds `--reserve-regs-iy` |
| `-clib=sdcc_ix` | SDCC with IX frame conventions as defined by cfg |

Example (verified on `+cpm`):

```text
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
```

## Limits

- Intended for **Z80-class** work in this toolchain.
- For **8080 / 8085 / gbz80** classic products, prefer **sccz80** (or 80cc), not zsdcc.
- Library directory is often still `lib/clibs/sdcc_ix` even for `sdcc_iy`. Read `lib/config/<target>.cfg`.

## Truth

- Binary: `bin/z88dk-zsdcc` (when built with SDCC)
- Patch and notes: `src/zsdcc/`
- SDCC revision: `changelog.txt` / README

## Related

- [Compilers](Compilers)
- [Tool — zcc](Tool---zcc)
