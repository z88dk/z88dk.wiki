<!-- draft:verified -->

# math16 (half float, adjunct)

**math16** is the z88dk **adjunct** half-precision floating-point library (IEEE-754 binary16 style). It is built for speed (for example graphics). It is **not** a full main maths library.

math16 stays an adjunct (`--math16`). It does not replace `-lm`. From v2.5, a program that also needs a main float library for stdio gets math32 from `-lm` (`-lm --math16` or `--math32 --math16`). Before v2.5 that `-lm` was genmath (classic) or math48 (newlib). A 6-byte main library is `--genmath` or `--math48` (sccz80 or 80cc). An 8-byte main library is `--mbf64`. math16 alone does not supply those conversion paths.

`+zx81` and `+lambda` `-lm` is `genmath_zx81`, not math32. ROM maths stays `-lmz` (`mzx`, `m2068`, `cpc_math`, `z88_math`, `m81`, `mlambda_tiny`). See [Classic Maths Libraries](Classic--Maths-Libraries).

There is **no** `math16_vm1` product.

## Quick start

Compute with half floats. Add a main library when you need printing:

```text
zcc +cpm --math16 -vn prog.c -o prog
zcc +cpm --math32 --math16 -vn prog.c -o prog
```

The `--math16` alias expands to `-lmath16@{ZCC_LIBCPU}` and related defines (see `zcc +target -h`).

Printing uses the main library. Classic zsdcc scans `printf` literals in that same `zcc` command. math16 does not supply `%f`, `%e`, or `%g`.

## Capability summary

| | |
|--|--|
| Role | **Adjunct** half / `_Float16`-style compute library |
| Needs for stdio | A **full** main maths library. From v2.5, `-lm` is math32 |
| Link | `math16.lib` and CPU variants under `lib/clibs/` |
| Stack-only products | `math16_8085.lib`, `math16_8080.lib`, `math16_gbz80.lib` |
| vm1 | **No** math16 product |
| sccz80 | `l_f16_*` helpers. `_Float16` / `half_t` as documented |
| sdcc | Explicit `___h*` helpers where used. No native `_Float16` codegen |
| Not | A standalone replacement for math32 or genmath |

## Headers

Classic `include/math.h` notes that math16 is an adjunct and includes `math/math_math16.h`.

## Products in this tree

```text
math16.lib
math16_8080.lib
math16_8085.lib
math16_gbz80.lib
math16_z80n.lib
math16_z180.lib
math16_ez80_z80.lib
math16_r2ka.lib
math16_r4k.lib
math16_r6k.lib
math16_kc160.lib
math16_ixiy.lib
```

`--math16` selects the product for the active CPU through `@{ZCC_LIBCPU}`. There is no separate `--math16_8080` flag.

8080, 8085, and gbz80 cores are stack-only (no `exx` / IX / IY). Packed half multiply uses an 11×11 product. Higher C functions on those CPUs use sccz80 only (zsdcc is Z80-only).

## Notes

1. Prefer the zcc **`--math16`** alias so CPU-specific library naming stays consistent with `ZCC_LIBCPU`.
2. For performance work, measure with [ticks](Tool---ticks) and the recipes under `support/benchmarks` where present.
3. Internal widened formats (for example f24 work in some ports) are implementation detail. The public type is half / math16 as declared in the headers.
4. Do **not** call math16 a full IEEE main library. That role is **math32** (or another main package).

## Smoke tests

```text
zcc +cpm -clib=8085 --math16 -vn hi.c -o m16_85
zcc +cpm -clib=8080 --math16 -vn hi.c -o m16_80
zcc +test -clib=gbz80 --math16 -vn hi.c -o m16_gb
```

## Related

- [math32](Math32) (full IEEE single main library)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Tool — zcc](Tool---zcc)
- [Benchmarks](Benchmarks)
