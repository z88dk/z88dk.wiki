<!-- draft:verified -->

# math16 (half float, adjunct)

**math16** is the z88dk **adjunct** half-precision floating-point library (IEEE-754 binary16 style). It is built for speed (for example graphics). It is **not** a full main maths library.

For **stdio** support (printf / format conversion and related facilities) you need a **full** main float library as well — typically **[math32](Math32)** (`--math32 --math16`) or another main classic option such as `-lm` with `--math16`. math16 alone does not supply those conversion paths.

## Quick start

Compute with half floats (plus a main lib when you need printing):

```text
zcc +cpm --math16 -vn prog.c -o prog
zcc +cpm --math32 --math16 -vn prog.c -o prog
```

The `--math16` alias expands to `-lmath16@{ZCC_LIBCPU}` and related defines (see `zcc +target -h`).

## Capability summary

| | |
|--|--|
| Role | **Adjunct** half / `_Float16`-style compute library |
| Needs for stdio | A **full** main maths library (e.g. **math32**, genmath via `-lm`) for conversion / printf |
| Link | `math16.lib` and CPU variants under `lib/clibs/` |
| 8085 | `math16_8085.lib` present in this tree (**no** `math16_8080`) |
| sccz80 | `l_f16_*` style helpers; `_Float16` / `half_t` as documented |
| sdcc | explicit `___h*` helpers where used; no assume native `_Float16` codegen |
| Not | A standalone replacement for math32 or genmath |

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
4. Do **not** call math16 a full IEEE main library; that role is **math32** (or other main packages).

## Smoke test (8085, this tree)

```text
zcc +cpm -clib=8085 --math16 -vn hi.c -o m16_85
```

Links `math16_8085` successfully (changelog **v2.5**).

## Related

- [math32](Math32) (full IEEE single main library)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Tool — zcc](Tool---zcc)
- [Benchmarks](Benchmarks)
