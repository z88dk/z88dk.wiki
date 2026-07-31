<!-- draft:verified -->

# math32 (IEEE single)

**math32** is the z88dk **full** 32-bit floating-point library in IEEE-754 single-precision format (native float layout for zsdcc). It is a **main** maths library: link it for complete float arithmetic and the usual higher-level `math.h` functions. It is **not** an adjunct library.

IEEE-754 compliance is full for normal use, with only **small exceptions** (non-normalised / subnormal edge cases and minor rounding deviations). See the package readme for algorithm detail.

Among classic options it sits beside genmath, mbf32, dai32, and machine ROM maths — choose one main float library per program unless you deliberately mix adjuncts such as **math16**.

## Quick start

Via zcc alias (expands to library + defines; see `zcc +target -h`):

```text
zcc +cpm --math32 -vn prog.c -o prog
```

Equivalent idea: link `-lmath32` (or the CPU-specific name) and set the defines the alias adds. Prefer the alias unless you know the expanded form.

## Capability summary

| | |
|--|--|
| Role | **Full** IEEE-754 single-precision main library (not an adjunct) |
| Format | 32-bit float in `dehl` (see package readme) |
| IEEE | Full single format; small exceptions on non-normals and minor rounding |
| Stdio | Works as the main float backend for conversion / printf-style use (with the usual classic/newlib stdio setup) |
| Compilers | sccz80 and zsdcc interfaces (classic link recipes); 8085 via sccz80/80cc + `-clib=8085` |
| 8085 | `math32_8085.lib` present in this tree (**no** `math32_8080`) |
| Other CPU products | `math32.lib`, `_z80n`, `_z180`, `_ez80_z80`, `_r2ka`, `_r4k`, `_kc160`, `_ixiy`, … under `lib/clibs/` |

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
2. For 8085, use the **8085** library product and an 8085 compile (`-m8085` / 8085 target CLIB). There is no 8080 math32 product.
3. Half-precision work is separate: use **[math16](Math16)** as an **adjunct** (often with math32 still linked for stdio conversion).
4. Benchmarks: report numbers only. See [Benchmarks](Benchmarks).

## Smoke test (8085, this tree)

```text
zcc +cpm -clib=8085 --math32 -vn hi.c -o m32_85
```

Links `math32_8085` successfully (changelog **v2.5**).

## Related

- [math16](Math16) (adjunct half-float)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Tool — zcc](Tool---zcc) (`--math32` alias)
