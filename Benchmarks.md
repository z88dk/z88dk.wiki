
## Benchmarks

Recorded classic timings and compile recipes live under [`support/benchmarks`](https://github.com/z88dk/z88dk/tree/master/support/benchmarks). Each program directory has:

* a top-level `readme.txt` with a **CLASSIC Z80 / 8085 SUMMARY** and a full multi-toolchain archive  
* `z88dk-classic/readme.txt` (and other toolchain dirs) with compile recipes and full RESULT blocks  

Summary n-body / mandelbrot tables for math32 also appear in [`libsrc/math/float/math32/readme.md`](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md).

### How timings are taken

Preferred method: classic `+test`, **TIMER** region only (not printf):

```
zcc +test -vn -DSTATIC -DTIMER -D__Z88DK -O2 n-body.c -o n-body.bin --math32 -m -lndos
z88dk-ticks n-body.bin -x n-body.map -start TIMER_START -end TIMER_STOP -counter 999999999999
```

* **8085:** add `-clib=8085` on the compile line and `-m8085` to `z88dk-ticks`.  
* **MBF32:** use `--math-mbf32` (with `-clib=8085` this selects `mbf32_8085`; there is no `--math-mbf32_8085`).  
* **math32 on 8085:** `--math32` + `-clib=8085` selects `math32_8085` (no `--math32_8085` flag).  
* **80cc:** `-compiler=80cc`. Classic sources use `__asm__("TIMER_START:")` when `__80CC` is defined (`intrinsic_label` is for sccz80/zsdcc).

Rows marked **(Jul 2026)** were measured (or remeasured) with this TIMER method. Older multi-library rows on this page may be historical (some originally printf-inclusive) and are kept only for rough cross-library context.

### Compilers covered in the classic summaries

| Compiler | Notes |
|----------|--------|
| **sccz80** | Default classic C compiler; full float library choice |
| **80cc** | `z88dk-80cc` via `-compiler=80cc`; z80 and 8085 primary |
| **zsdcc** | z80-only (no 8085) |

**80cc caveats (do not invent RESULT rows for these):**

* **n-body** + math32: builds; second energy invalid — omitted  
* **whetstone** + math32: does not reach `TIMER_STOP` in usable time — omit; use **mbf32**  
* **binary-trees**: builds; TIMER completes but cycle counts are far below sccz80 — not published until correctness verified  
* **dhrystone**: 80cc IR error on struct copy  
* **sorting**: link failure (`qsort` / helpers) under 80cc  

---

### Classic z80 / 8085 — integer and mixed

#### [sieve](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/sieve)

Primes in [2, 7999]; 1007 primes. Loop-heavy.

| Compiler | CPU | Ticks |
|----------|-----|------:|
| sccz80 | z80 | 4_769_143 |
| sccz80 | 8085 | 5_129_695 |
| 80cc | z80 | 6_560_973 (Jul 2026) |
| 80cc | 8085 | 5_607_379 (Jul 2026) |
| zsdcc | z80 | 4_110_873 |

#### [fannkuch](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/fannkuch)

N=7. Integer permutations.

| Compiler | CPU | Ticks |
|----------|-----|------:|
| sccz80 | z80 | 75_381_296 |
| sccz80 | 8085 | 64_389_094 |
| 80cc | z80 | 88_892_408 (Jul 2026, `-O2 --opt-code-speed`) |
| 80cc | 8085 | 77_390_398 (Jul 2026) |
| zsdcc | z80 | 59_756_269 |

#### [pi](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/pi)

`pi.c` (no `ldiv`), 800 decimal places; 32-bit integer math stress.

| Compiler | CPU | Ticks |
|----------|-----|------:|
| sccz80 | z80 | 4_028_061_102 |
| sccz80 | 8085 | 7_824_146_079 |
| 80cc | z80 | 4_197_516_586 (Jul 2026) |
| 80cc | 8085 | 8_011_487_245 (Jul 2026) |
| zsdcc | z80 | 4_013_954_322 |

#### [binary-trees](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/binary-trees)

N=8; malloc/free under tree construction. Classic sccz80 uses `--math-mbf32` + heap amalloc for float prints/helpers.

| Compiler | CPU | Library | Ticks |
|----------|-----|---------|------:|
| sccz80 | z80 | mbf32 | 145_563_150 |
| sccz80 | 8085 | mbf32 | 137_783_936 |
| zsdcc | z80 | math48 | 150_118_736 |
| 80cc | z80/8085 | mbf32 | *not published* (TIMER too low vs sccz80; verify correctness) |

---

### Classic z80 / 8085 — floating point

#### [n-body](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/n-body)

N=1000. Energy pair should be near `-0.169075164` / `-0.169087605` (IEEE); MBF32 prints a different pair.

| Compiler | CPU | Library | Ticks | Notes |
|----------|-----|---------|------:|-------|
| sccz80 | z80 | math32 | 1_000_372_169 | Jul 2026 |
| sccz80 | 8085 | math32 | 1_986_100_862 | Jul 2026 |
| sccz80 | z80 | mbf32 | 1_835_079_611 | Jul 2026 |
| sccz80 | 8085 | mbf32 | 1_849_800_062 | Jul 2026 |
| 80cc | * | math32 | — | builds; **invalid** 2nd energy |

Wider library comparison (sccz80 unless noted; Jul 2026 for marked rows):

Library | Compiler | Value 1 | Value 2 | Ticks
-|-|-|-|-
correct values | --> | -0.169075164 | -0.169087605 |
genmath | sccz80 | -0.169075164 | -0.169087605 | 3_652_736_949
mbf32 (gbz80) | sccz80 | -0.169075083 | -0.169086337 | 2_555_855_304
math48 | sccz80 | -0.169075164 | -0.169087605 | 2_377_856_525
cpcmath | sccz80 | -0.16907516 | -0.16908760 | 2_110_177_022
mbf32 (z80) (Jul 2026) | sccz80 | -0.1699168 | -0.1699168 | 1_835_079_611
mbf32_8085 (Jul 2026) | sccz80 | -0.1699168 | -0.1699168 | 1_849_800_062
daimath32 | sccz80 | -0.1690751 | -0.1690863 | 1_899_271_269
bbcmath | sccz80 | -0.16907516 | -0.16908760 | 1_655_789_776
math32 (Jul 2026) | sccz80 | -0.1690752 | -0.1690864 | 1_000_372_169 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#n-body)
math32_z80n (Jul 2026) | sccz80 | -0.1690752 | -0.1690864 | 0_521_986_846 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#n-body)
math32_z180 (ez80) (Jul 2026) | sccz80 | -0.1690752 | -0.1690864 | 0_500_336_363 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#n-body)
math32_8085 (Jul 2026) | sccz80 | -0.1690752 | -0.1690864 | 1_986_100_862 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#n-body)

#### [mandelbrot](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/mandelbrot)

w=h=60 portrait.

| Compiler | CPU | Library | Ticks |
|----------|-----|---------|------:|
| sccz80 | z80 | math32 | 1_152_093_641 (Jul 2026) |
| sccz80 | 8085 | math32 | 1_403_401_196 (Jul 2026) |
| 80cc | z80 | math32 | 1_290_571_216 (Jul 2026) |
| 80cc | 8085 | math32 | 2_752_742_816 (Jul 2026) |
| sccz80 | 8085 | mbf32 | 1_805_825_674 (Jul 2026) |

Wider comparison:

Library | Compiler | Ticks
-|-|-
genmath | sccz80 | 3_589_992_847
math48 | zsdcc | 3_766_086_833
math48 | sccz80 | 3_266_168_305
mbf32 (z80) (Jul 2026) | sccz80 | 1_798_158_288
mbf32_8085 (Jul 2026) | sccz80 | 1_805_825_674
math32 | zsdcc | 1_410_662_416
math32 (Jul 2026) | sccz80 | 1_152_093_641 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#mandelbrot)
math16 | sccz80 | 1_103_113_465
math32_z80n (Jul 2026) | sccz80 | 0_789_862_938 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#mandelbrot)
math32_z180 (ez80) (Jul 2026) | sccz80 | 0_740_954_524 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#mandelbrot)
math32_8085 (Jul 2026) | sccz80 | 1_403_401_196 [*](https://github.com/z88dk/z88dk/blob/master/libsrc/math/float/math32/readme.md#mandelbrot)
80cc math32 (Jul 2026) | 80cc | 1_290_571_216
80cc math32_8085 (Jul 2026) | 80cc | 2_752_742_816

#### [fasta](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/fasta)

N=1000. Classic builds use heap amalloc where noted in `z88dk-classic/readme.txt`.

| Compiler | CPU | Library | Ticks |
|----------|-----|---------|------:|
| sccz80 | z80 | math32 | 122_328_869 (Jul 2026) |
| sccz80 | 8085 | math32 | 216_105_363 (Jul 2026) |
| 80cc | z80 | math32 | 273_699_521 (Jul 2026) |
| 80cc | 8085 | math32 | 560_041_296 (Jul 2026) |
| sccz80 | z80 | mbf32 | 165_734_164 (Jul 2026) |
| sccz80 | 8085 | mbf32 | 205_137_817 (Jul 2026) |

#### [spectral-norm](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/spectral-norm)

N=100. Long-running float stress.

| Compiler | CPU | Library | Ticks |
|----------|-----|---------|------:|
| sccz80 | z80 | math32 | 9_805_013_165 (Jul 2026) |
| sccz80 | 8085 | math32 | 19_330_977_133 (Jul 2026) |
| 80cc | z80 | math32 | 10_312_576_631 (Jul 2026) |
| 80cc | 8085 | math32 | 20_146_695_596 (Jul 2026) |
| sccz80 | z80 | mbf32 | 6_346_228_466 (Jul 2026) |
| sccz80 | 8085 | mbf32 | 6_227_757_878 (Jul 2026) |

Wider comparison (historical + Jul 2026 where marked):

Library | Compiler | Value | Ticks
-|-|-|-
correct value | --> | 1.274219991 |
genmath | sccz80 | 1.274219989 | 14_817_735_124
math32 | zsdcc | 1.274219 | 10_003_973_822
math32 (Jul 2026) | sccz80 | 1.274219 | 09_805_013_165
math48 | sccz80 | 1.274219989 | 09_035_519_932
bbcmath | sccz80 | 1.27421999 | 08_017_859_189
mbf32 (gbz80) | sccz80 | 1.274220 | 07_941_220_888
daimath32 | sccz80 | 1.274220 | 07_483_466_471
cpcmath | sccz80 | 1.27421998 | 06_834_032_841
mbf32 (z80) (Jul 2026) | sccz80 | 1.274220 | 06_346_228_466
mbf32_8085 (Jul 2026) | sccz80 | 1.274220 | 06_227_757_878
math32_z80n | sccz80 | 1.274219 | 06_396_544_633
math32_z180 (ez80) | sccz80 | 1.274219 | 06_120_760_761
math32_8085 (Jul 2026) | sccz80 | 1.274219 | 19_330_977_133
80cc math32 (Jul 2026) | 80cc | 1.274219 | 10_312_576_631
80cc math32_8085 (Jul 2026) | 80cc | 1.274219 | 20_146_695_596

#### [whetstone](https://github.com/z88dk/z88dk/tree/master/support/benchmarks/whetstone)

LOOPS=10, ITERATIONS=1 default. Report float format with KWIPS/MWIPS in full RESULT blocks.

| Compiler | CPU | Library | Ticks |
|----------|-----|---------|------:|
| sccz80 | z80 | mbf32 | 544_395_320 (Jul 2026) |
| sccz80 | 8085 | mbf32 | 548_321_291 (Jul 2026) |
| 80cc | z80 | mbf32 | 558_782_473 (Jul 2026) |
| 80cc | 8085 | mbf32 | 561_486_320 (Jul 2026) |
| sccz80 | z80 | genmath | 1_284_172_870 |
| 80cc | * | math32 | **omit** (no `TIMER_STOP`) |

Example KWIPS from classic RESULT (sccz80 mbf32 z80, Jul 2026):  
time @ 4 MHz ≈ 136.1 s → KWIPS ≈ 7.35 → MWIPS ≈ 0.00735.

---

### Example classic recipes

**sccz80 math32 (z80):**

```
zcc +test -vn -DSTATIC -DTIMER -D__Z88DK -O2 n-body.c -o n-body.bin --math32 -m -lndos
z88dk-ticks n-body.bin -x n-body.map -start TIMER_START -end TIMER_STOP -counter 999999999999
```

**sccz80 math32 (8085):**

```
zcc +test -clib=8085 -vn -DSTATIC -DTIMER -D__Z88DK -O2 n-body.c -o n-body.bin --math32 -m -lndos
z88dk-ticks -m8085 n-body.bin -x n-body.map -start TIMER_START -end TIMER_STOP -counter 999999999999
```

**80cc math32 (z80):**

```
zcc +test -compiler=80cc -vn -DSTATIC -DTIMER -D__Z88DK -O3 --opt-code-speed=inlineints mandelbrot.c -o mandelbrot.bin --math32 -m -lndos
z88dk-ticks mandelbrot.bin -x mandelbrot.map -start TIMER_START -end TIMER_STOP -counter 999999999999
```

**80cc mbf32 (8085):**

```
zcc +test -clib=8085 -compiler=80cc -vn -DSTATIC -DTIMER -D__Z88DK -O2 whetstone.c -o whetstone.bin --math-mbf32 -m -lndos
z88dk-ticks -m8085 whetstone.bin -x whetstone.map -start TIMER_START -end TIMER_STOP -counter 999999999999
```

---

### Where to look next

| Need | Location |
|------|----------|
| Classic z80/8085 one-page tables | this wiki section / parent `readme.txt` summaries |
| Full RESULT history, bytes, KWIPS, other CPUs | `support/benchmarks/<bench>/z88dk-classic/readme.txt` |
| Other compilers (Hi-Tech, IAR, SDCC standalone, newlib) | sibling dirs under each bench |
| math32 algorithm notes + opt paths | `libsrc/math/float/math32/readme.md` |
| Root project overview | [README.md Benchmarks](https://github.com/z88dk/z88dk/blob/master/README.md) |
