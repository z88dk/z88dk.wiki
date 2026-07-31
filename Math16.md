<!-- draft:verified -->

# math16 (half float)

**math16** is the half-precision floating-point adjunct library. It is built for speed (for example graphics), not for printf/dtoa convenience.

## Quick start

```text
zcc +cpm --math16 -vn prog.c -o prog
```

The `--math16` alias expands to `-lmath16@{ZCC_LIBCPU}` and related defines (see `zcc +target -h`).

## Capability summary

| | |
|--|--|
| Role | Half / `_Float16`-style compute adjunct |
| Link | `math16.lib` and CPU variants under `lib/clibs/` |
| 8085 | `math16_8085.lib` present in this tree |
| sccz80 | `l_f16_*` style helpers (classic math16 design) |
| sdcc | explicit `___h*` helpers where used; no assume native `_Float16` codegen |
| Not | stdio half formatting; not a hard dependency on math32 for basic use |

## Headers

Classic `include/math.h` notes that math16 is an adjunct and includes `math/math_math16.h`.

## Products in this tree

```text
math16.lib
math16_8085.lib
math16_z80n.lib
math16_z180.lib
math16_ez80_z80.lib
math16_r2ka.lib
math16_r4k.lib
math16_kc160.lib
math16_ixiy.lib
```

## Notes

1. Prefer the zcc **`--math16`** alias so CPU-specific library naming stays consistent with `ZCC_LIBCPU`.
2. For performance work, measure with [ticks](Tool---ticks) and the recipes under `support/benchmarks` where present.
3. Internal widened formats (for example f24-style work in some ports) are implementation detail. Public edge type is half / math16 API as declared in the headers.

## Smoke test (8085, this tree)

```text
zcc +cpm -clib=8085 --math16 -vn hi.c -o m16_85
```

Links `math16_8085` successfully (changelog **v2.5**).

## Related

- [math32](Math32)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Tool — zcc](Tool---zcc)
- [Benchmarks](Benchmarks)
