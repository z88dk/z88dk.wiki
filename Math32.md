<!--
  wiki-draft-status: verified
  audience: experienced
  phase: C
  verified-date: 2026-07-30
  truth: lib/clibs/math32*.lib, libsrc math32 readme, zcc --math32 alias, include/math.h
-->

# math32 (IEEE single)

**math32** is the z88dk 32-bit IEEE-754 (mostly) floating-point package. It is an **adjunct** library: you link it when you need IEEE single floats, it is not the only classic float option.

## Quick start

Via zcc alias (expands to library + defines; see `zcc +target -h`):

```text
zcc +cpm --math32 -vn prog.c -o prog
```

Equivalent idea: link `-lmath32` (or the CPU-specific name) and set the defines the alias adds. Prefer the alias unless you know the expanded form.

## Capability summary

| | |
|--|--|
| Format | IEEE-ish 32-bit float in `dehl` (see package readme) |
| Compilers | sccz80 and zsdcc interfaces (classic link recipes) |
| 8085 | `math32_8085.lib` present in this tree |
| Other CPU products | `math32.lib`, `_z80n`, `_z180`, `_ez80_z80`, `_r2ka`, `_r4k`, `_kc160`, `_ixiy`, … under `lib/clibs/` |
| Not | A full stdio/printf story by itself — formatting is separate |

## Headers

When `__MATH_MATH32` is defined, classic `include/math.h` pulls in `math/math_math32.h`.

## Truth in the tree

| Path | Role |
|------|------|
| `lib/clibs/math32*.lib` | Linked products |
| `libsrc/math/float/math32/readme.md` | Design, format, algorithm notes |
| `support/benchmarks/` | Cycle numbers for float benches |
| [Classic Maths Libraries](Classic--Maths-Libraries) | Comparison with genmath, mbf32, math48, … |

## Notes

1. math32 is optimised for CPUs with useful multiply assists (z180/ez80 `mlt`, z80n `mul de`, Rabbit mul). Plain z80 uses a software path.
2. For 8085, use the **8085** library product and an 8085 compile (`-m8085` / 8085 target CLIB).
3. Benchmarks: report numbers only. See [Benchmarks](Benchmarks).

## Related

- [math16](Math16)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Tool — zcc](Tool---zcc) (`--math32` alias)
