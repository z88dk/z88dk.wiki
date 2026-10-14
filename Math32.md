# math32 (IEEE single)

**math32** is the z88dk **full** 32-bit floating-point library in IEEE-754 single-precision format (native float layout for zsdcc). It is a **main** maths library. Link it for float arithmetic and the usual `math.h` functions. It is **not** an adjunct library.

From z88dk v2.5, `-lm` and `--math32` are the same link. Both set IEEE mode, `__MATH_MATH32`, `CLIB_32BIT_FLOATS=1`, and `-lmath32@{ZCC_LIBCPU}`. Before v2.5, `-lm` did not select this library (classic genmath, newlib math48).

To keep a wider mantissa: `--genmath` or `--math48` (6-byte, sccz80 or 80cc; zsdcc still stores 4 bytes), or `--mbf64` (8-byte, either compiler).

`+zx81` and `+lambda` cannot use math32: `-lm` stays `genmath_zx81` because the ROM interrupt does not save AF'. ROM maths stays `-lmz`: `+zx` and classic `+zxn` `mzx`, `+ts2068` `m2068`, `+cpc` `cpc_math`, `+z88` `z88_math`, `+zx81` `m81`, `+lambda` `mlambda_tiny`. `showlib3d` (`+zx`, `+msx`, `+vz`, `+px8`) and `sndtest` (`+zx`, `+vz`) stay on `--genmath`.

IEEE-754 compliance is full for normal use, with only **small exceptions** (non-normalised / subnormal edge cases and minor rounding deviations). See the package readme for algorithm detail.

Among classic options it sits beside genmath, mbf32, dai32, and machine ROM maths. Choose one main float library per program unless you mix an adjunct such as **math16**.

## Quick start

The zcc alias expands to the library and defines. See `zcc +target -h`.

```text
zcc +cpm --math32 -vn prog.c -o prog
```

You can link `-lmath32` (or the CPU-specific name) and set the same defines by hand. Prefer the alias unless you know the expanded form.

## Capability summary

| | |
|--|--|
| Role | **Full** IEEE-754 single-precision main library (not an adjunct) |
| Format | 32-bit float in `dehl` (see package readme) |
| IEEE | Full single format. Small exceptions on non-normals and minor rounding |
| Stdio | Main float backend for classic `%f` / `%e` / `%g` and newlib printf on Z80-family |
| Compilers | sccz80 and zsdcc on Z80-family CPUs. Stack-only cores use sccz80 (or 80cc). zsdcc is Z80-only |
| Default (`-lm`) | math32, including `math32_8080`, `math32_8085`, `math32_gbz80`, `math32_vm1`. `--math-mbf32` is the Microsoft option |

## Products in this tree

| Library | CPU |
|---------|-----|
| `math32.lib` | Z80 |
| `math32_ixiy.lib` | Z80 with `-IXIY` |
| `math32_z80n.lib` | ZX Spectrum Next (z80n) |
| `math32_z180.lib` | Z180 |
| `math32_ez80_z80.lib` | eZ80 (Z80 mode) |
| `math32_r2ka.lib` / `math32_r4k.lib` / `math32_r6k.lib` | Rabbit |
| `math32_kc160.lib` | KC160 |
| `math32_8085.lib` | 8085 |
| `math32_8080.lib` | 8080 |
| `math32_vm1.lib` | KR580VM1 |
| `math32_gbz80.lib` | Game Boy (gbz80) |

`--math32` expands to `-lmath32@{ZCC_LIBCPU}`. Examples: `-clib=8080` selects `math32_8080`. `-clib=8085` selects `math32_8085`. `-clib=vm1` selects `math32_vm1`. `-clib=gbz80` selects `math32_gbz80`. There is no separate `--math32_8080` flag.

Z80-family cores use hardware multiply where the CPU has it (z180/ez80 `mlt`, z80n `mul de`, Rabbit mul). Plain z80 uses a software mantissa path.

Classic TIMER for z180 uses `+test -clib=z180` and `z88dk-ticks -mz180`. For z80n use `-clib=z80n` and `-mz80n`. z180 ticks are not eZ80 ticks. Extra-CPU tables live in the package [readme](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#benchmarks).

The 8080, 8085, vm1, and gbz80 cores are stack-only. They do not use `exx` or index registers. Higher C functions on those CPUs are built with **sccz80 only**.

On vm1, do not `pop af` of unknown contents. Matched `push af` / `pop af` is safe. Unknown `pop af` can swap the data RAM bank.

## Classic float text

Classic `%f` / `%e` / `%g` call `ftoa` / `ftoe` / `ftog`. math32 does not ship a C text layer.

| CPU | Path |
|-----|------|
| Z80 family | Classic wrappers call stdlib `asm_dtoa` / `asm_dtoe` / `asm_dtog` (EXX + IX). Newlib printf calls `__dtoa__` directly |
| 8080 / 8085 / vm1 / gbz80 | Stack-only `f32_ftoa` / `f32_ftoe` / `f32_ftog`. The float lives in DEHL. Workspace is 32 bytes on the stack. No IX. No EXX |

The stack-only engine matches the Z80 C11 print contract used by `test/suites/math` (`test_math32_printf`) and `test/suites/stdio` (`test_sprintf_{8080,8085,vm1,gbz80,r2ka,r4k,r6k}.bin` with `--math32`). Integer `sscanf` is in `test_scanf*.bin`. There is no `%f` scanf on the stack-only cores.

### Classic zsdcc

sccz80, 80cc, and classic zsdcc read each `printf` format literal and link `%f`, `%e`, and `%g` when the source uses them. The zsdcc scan runs in the same `zcc` command (`zpragma -autoformat`).

`--math32` selects IEEE 32-bit floats. It does not enable those converters by itself.

A format that is not a string literal is not scanned. A separate `zcc -c` drops the scan. Without the converter, classic printf writes the letter `f`, `e`, or `g`.

Set the converters yourself in either of these cases:

1. `#pragma printf = "%f %e %g"`
2. `-pragma-define:CLIB_OPT_PRINTF=0x951BF7BF`

`0x951BF7BF` is the classic default mask plus `%e`, `%f`, and `%g`. That define replaces the scan. See [Classic pragmas](Classic--Pragmas#configuring-printf-and-scanf-converters).

Newlib reads this scan. When it names a float converter the library mask omits, the CRT builds `vfprintf` from the mask OR the scan. An explicit `CLIB_OPT_PRINTF` replaces both.

Do not set `NEED_printf` from `CLIB_32BIT_FLOATS` alone. That pulls the float print engine into IEEE programs that do not print.

Shared `libsrc/math/float/cimpl/ftoe.c` stays for mbf32, am9511, mbf64, daimath32, and cpcmath.

## Accuracy (n-body)

Classic `+test` PRINTF, N=1000, sccz80 `--math32`.

| CPU | Printed energy | First error | Second error |
|-----|----------------|-------------|--------------|
| z80 and 8085 | `-0.1690752` / `-0.1690861` | `5 * 10^(-8)` | `2 * 10^(-6)` |

The two cores print the same energies.
The second energy is closer to the reference `-0.169087605`.
The August 8085 print was `-0.1690808`.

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

1. Half-precision work is separate. Use **[math16](Math16)** as an **adjunct**. Pair it with math32 when you need stdio conversion.
2. Benchmarks: report published numbers only. See [Benchmarks](Benchmarks).

## Smoke tests

```text
zcc +cpm -clib=8085 --math32 -vn hi.c -o m32_85
zcc +cpm -clib=8080 --math32 -vn hi.c -o m32_80
zcc +test -clib=vm1 --math32 -vn hi.c -o m32_vm1
zcc +test -clib=gbz80 --math32 -vn hi.c -o m32_gb
```

## Related

- [math16](Math16) (adjunct half-float)
- [Classic Maths Libraries](Classic--Maths-Libraries)
- [Classic 8080 / 8085](Classic-8080)
- [KR580VM1](kr580vm1)
- [Tool — zcc](Tool---zcc) (`--math32` alias)
