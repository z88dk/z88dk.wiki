# Benchmark Strategy

In all cases a simple compile is done to verify the programs generate correct results. Then the programs are compiled for a minimal target `+test` that eliminates as much unnecessary code as possible; this includes elimination of stdio and as many device drivers as possible. Total program size is recorded (this includes the `CODE`, `DATA` and `BSS` sections but does not include the stack) and the execution time is measured by ticks. `z88dk-ticks` is a command line z80 emulator that comes with z88dk and can measure execution time of program fragments exactly.

In the tables below, the best **speed** result (lowest cycle count / wall clock, or highest KWIPS for Whetstone) is shown in **bold** separately for the **z80** and **8085** categories when both are present. **z180** and **z80n** rows are listed for comparison but are not bolded for speed. Smallest **SIZE** remains a single overall figure where bolded.

Program-level sources and recipes live under `support/benchmarks` (each program has a top-level `readme.txt`). Bytes and ticks per CPU and compiler are recorded in [z88dk-bench](https://github.com/z88dk/z88dk-bench). Charts of that history are on [z88dk-bench](https://z88dk.github.io/z88dk-bench/). The `sccz80+inline` column is measured with `--opt-code-speed=inlineints`.

Published TIMER rows stay **z80** and **8085**. math32 also builds for 8080, gbz80, and vm1. math16 also builds for 8080 and gbz80. Those products have no published TIMER rows on this page.

Tick tables that name math32 are the v2.5 `-lm` result (`-lm` and `--math32` link the same library). Tables that were measured with `-lm` before v2.5 are genmath (classic) or math48 (newlib). Do not overwrite those numbers with a v2.5 `-lm` run.

A new 6-byte run uses `--genmath` or `--math48` with sccz80 or 80cc. zsdcc rows stay 4-byte IEEE even with `--math48`. An 8-byte run uses `--mbf64` with either compiler. Small differences versus a published math32 row are normal after a toolchain rebuild; a change of library (genmath or math48 versus math32) is not a small difference.

`+zx81` and `+lambda` are not in these tables. Their `-lm` stays `genmath_zx81`. ROM maths stays `-lmz`: `+zx` and classic `+zxn` `mzx`, `+ts2068` `m2068`, `+cpc` `cpc_math`, `+z88` `z88_math`, `+zx81` `m81`, `+lambda` `mlambda_tiny`.

# Compilers

To put the current compilers and libraries for z88dk into context, the benchmarks are conducted against common alternatives.

## HITECH-C CPM v3.09

Hitech-C (CP/M-80) v 3.09 
Hitech's last CPM C compiler. One of the most capable native C compilers for CP/M. Runs under CP/M 2.2 and implements a large subset of C89. This compiler represents the best z80 native code generator. Hitech made this available for free many years ago.

[Efforts to maintain the v3.09 compiler](https://github.com/agn453/HI-TECH-Z80-C) are being made. Some benchmarks were run using Release 15, containing many patches including back ported from v7.80pl2 amongst many others.

## HITECH-C MSDOS v7.80 Patch Level 2

The last z80 compiler from Hi-Tech, cross compiles z80 and z180 code from MSDOS (and Linux). Supports banking into the full z180 address space. Seems to be near complete compliance with C89. Has both an integrated development environment `HPDZ` and command line `ZC` options.<br>Compiler kindly provided by [@artrag](https://github.com/artrag).

## IAR Z80 V4.06A

IAR's last z80 compiler running under windows. Although it's not currently listed on their webpage, they are willing to sell it to anyone who has the cash.

## SDCC

sdcc 4.6.0 #16608 (Linux)
sdcc is a current open source C cross compiler targeting several small CPUs including the z80. Its primary feature is that it supports a large subset of modern C standards (C89, C99, C11, C23).<br>In these tests the new register based calling convention `__sdcccall(1)` is enabled.

## Z88DK/SCCZ80_CLASSIC

z88dk's native C compiler sccz80 using the classic C library in z88dk. sccz80 is a derivative of small C with most small C limitations eliminated. Its primary feature is a comprehensive (classic) C library written in assembly language.<br>Rows labelled `/8085` were built with `-clib=8085` and timed with `z88dk-ticks -m8085` (Jul–Aug 2026). The dhrystone and fannkuch classic rows use `--opt-code-speed=inlineints` (Dec 10, 2026).

## Z88DK/80CC_CLASSIC

z88dk's experimental 80cc C compiler using the classic C library (Oct 15, 2026). Rows labelled `/8085` use `-clib=8085` and `z88dk-ticks -m8085`. Each Z80 TIMER row uses the faster of the stack pointer and `-fframe-pointer`. Only TIMER-validated results with correct program output are listed.

## Z88DK/SDCC_CLASSIC

zsdcc 4.6.0 #16639 is used to translate C code with z88dk supplying its (classic) C library and startup code for targets.<br>In these tests the traditional calling conventions `__sdcccall(0)`, with `__z88dk_callee` and `__z88dk_fastcall`, are enabled.

## Z88DK/SCCZ80_NEW

(Nightly build 28 April 2021) z88dk's native C compiler sccz80 using the new C library in z88dk. sccz80 is a derivative of small C with most small C limitations eliminated. Its primary feature is a comprehensive (new) C library written in assembly language.

## Z88DK/SDCC_NEW

zsdcc 4.6.0 #16639 is used to translate C code with z88dk supplying its (new) C library and startup code for targets.<br>In these tests the traditional calling conventions `__sdcccall(0)`, with `__z88dk_callee` and `__z88dk_fastcall`, are enabled.

# Binary-Trees

The purpose of this benchmark is to verify that malloc/free function trouble free and to measure the speed of malloc/free with allocations done in the context of constructing binary trees.

The work is to create binary trees - composed only of tree nodes all the way down-to depth 0, before any of those nodes are GC'd - using at-minimum the number of allocations of Jeremy Zerfas's C program. Don't optimize away the work.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	5821	| 298,416,076  	| 74.60 sec       |
| Hitech-C Z80 v7.80 |	4247	| 240,336,355	| 60.09 sec       |
| IAR Z80 V4.06A     |	4525	| 7,358,336,547	| 30 min 40 sec   |
| SDCC	             |  7196	| 193,466,493	| 48.37 sec       |
| Z88DK/SCCZ80_CLASSIC/8085| 3609 | 125,966,534 | 31.49 sec |
| Z88DK/SCCZ80_CLASSIC|	3806    | 139,738,149	| 34.93 sec       |
| Z88DK/80CC_CLASSIC/8085| 3621 | __125,194,602__ | __31.30 sec__ |
| Z88DK/80CC_CLASSIC| 3858 | __137,486,796__ | __34.37 sec__ |
| Z88DK/SCCZ80_NEW  |	2711	| 6,582,763,903	| 27 min 25 sec   |
| Z88DK/SDCC_CLASSIC|   3538	| 149,280,700	| 37.32 sec       |
| Z88DK/SDCC_NEW    | __2632__	| 6,570,984,020	| 27 min 23 sec   |

Notes:

* NEW library [Issue #113](https://github.com/z88dk/z88dk/issues/113) Library optimization for fast realloc causes slow free block search when a thousand blocks are allocated in this benchmark.
* IAR is likely implementing a heap similar to z88dk's new c library where an emphasis is placed on the speed of realloc().
* Z88DK/SCCZ80_CLASSIC/8085 uses classic mbf32 (Jul 2026).
* Z88DK/80CC_CLASSIC and /8085 use classic mbf32 (Oct 15, 2026 TIMER). PRINTF output matches the N=8 reference. The Z80 80cc row uses the stack pointer.

# Dhrystone 2.1

Dhrystone was a common synthetic benchmark for measuring the integer performance of compilers in the 1980s until more modern benchmarks replaced it. It attempts to simulate typical programs by executing a set of statements statistically determined from common programs in the wild.

The benchmark package is available for download.

|                   | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| DHRYSTONES/S| DMIPS  |
|-------------------|-----------|---------------|-----------------|-------------|--------|
|Hitech-C CPM v3.09 | 8988	| 356,235,065	| 89.06 sec	| 224.57	| 0.1278 |
|Hitech-C Z80 v7.80 | 7002	| 280,100,135	| 70.02 sec	| 285.61	| 0.1625 |
|IAR Z80 V4.06A     | 7371	| 306,860,580	| 76.72 sec	| 260.70	| 0.1484 |
|SDCC              | __6774__ | 274,542,684 | 68.64 sec | 291.39 | 0.1658 |							
|Z88DK/SCCZ80_CLASSIC/8085 | 7988	| 329,960,196	| 82.49 sec	| 242.45	| 0.1380 |
|Z88DK/SCCZ80_CLASSIC | 8579	| 368,421,478	| 92.11 sec	| 217.14	| 0.1236 |
|Z88DK/80CC_CLASSIC/8085 | 7802	| __287,860,112__	| __71.97 sec__	| __277.91__	| 0.1582 |
|Z88DK/80CC_CLASSIC | 8159	| 284,380,153	| 71.10 sec	| 281.31	| 0.1601 |
|Z88DK/SDCC_CLASSIC | 7852	| 246,162,688	| 61.54 sec	| 324.99	| 0.1850 |
|Z88DK/SDCC_NEW     | 6982	| __242,442,688__	| __60.61 sec__	| __329.97__	| 0.1878 |

Notes:

* Hitech-C Z80 v7.80 must be compiled with global optimizer set to two; higher causes the program to hang.
* Dhrystone 2.1 is deprecated because optimizing compilers can eliminate redundant statements that were intended to add to execution time. However many z80-era compilers ran this benchmark so it is also available in the z88dk repository.
* Z88DK/SCCZ80_CLASSIC, Z88DK/80CC_CLASSIC, and the /8085 rows are classic TIMER results (Dec 10, 2026 for sccz80, Nov 8, 2026 for 80cc). The Z80 80cc row uses the stack pointer.

# Fannkuch

The fannkuch benchmark is defined by programs in Performing Lisp Analysis of the FANNKUCH Benchmark, Kenneth R. Anderson and Duane Rettig. FANNKUCH is an abbreviation for the German word Pfannkuchen, or pancakes, in analogy to flipping pancakes. The conjecture is that the maximum count is approximated by n*log(n) when n goes to infinity.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	2771	| 56,614,856  	| 14.15 sec       |
| Hitech-C Z80 v7.80 |	__868__	| __51,982,515__	| __12.99 sec__   |
| IAR Z80 V4.06A     |	1347	| 56,708,022	| 14.18 sec       |
| SDCC	             |  946	| 55,733,097	| 13.93 sec       |
| Z88DK/SCCZ80_CLASSIC/8085| 1726 | 67,328,442 | 16.83 sec |
| Z88DK/SCCZ80_CLASSIC|	1939	| 71,927,137	| 17.98 sec       |
| Z88DK/80CC_CLASSIC/8085| 1607 | __53,080,371__ | __13.27 sec__ |
| Z88DK/80CC_CLASSIC| 1765 | 55,832,025 | 13.96 sec |
| Z88DK/SCCZ80_NEW  |	957	| 77,386,481	| 19.35 sec       |
| Z88DK/SDCC_CLASSIC|   2028	| 62,181,357	| 15.55 sec       |
| Z88DK/SDCC_NEW    |   1109	| 52,705,234	| 13.18 sec       |

# Fasta

The program should:
 - generate DNA sequences, by copying from a given sequence.
 - generate DNA sequences, by weighted random selection from 2 alphabets.
 - convert the expected probability of selecting each nucleotide into cumulative probabilities.
 - match a random number against those cumulative probabilities to select each nucleotide (use linear search or binary search).
 - use this naïve linear congruential generator to calculate a random number each time a nucleotide needs to be selected (don't cache the random number sequence).

|                    | SIZE | Z80 Cycles    | Wall Clock @4Mhz|
|--------------------|------|---------------|-----------------|
| Hitech-C CPM v3.09 | 5638 | 189,901,647   | 47.47 sec       |
| Hitech-C Z80 v7.80 | 4121 | DISQ          |                 |
| IAR Z80 V4.06A     | 6041 | 223,805,149   | 55.95 sec       |
| SDCC               | 6027 | 414,019,207   | 103.50 sec      |
| Z88DK/SCCZ80_CLASSIC| 3291 | 243,021,012  | 60.76 sec       |
| Z88DK/SCCZ80_NEW  | __2998__ | 204,281,085 | 51.07 sec       |
| Z88DK/SDCC_CLASSIC| 4022 | 241,418,675   | 60.35 sec       |
| Z88DK/SDCC_NEW    | 3148 | 241,744,905   | 60.44 sec       |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 4811 | 194,305,817 | 48.58 sec |
| Z88DK/SCCZ80_CLASSIC/MBF32| 4796 | 165,734,164 | 41.43 sec |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 5274 | __185,509,368__ | __46.38 sec__ |
| Z88DK/80CC_CLASSIC/8085/MATH32| 5313 | 187,197,366 | 46.80 sec |
| Z88DK/SCCZ80_CLASSIC/MATH32| 4382 | 123,869,965 | 30.97 sec |
| Z88DK/80CC_CLASSIC/MATH32| 4479 | __123,339,059__ | __30.83 sec__ |
| Z88DK/SCCZ80_NEW/MATH32| 3578 | 123,869,632 | 30.97 sec |
| Z88DK/SDCC_CLASSIC/MATH32| 5118 | 160,100,504 | 40.03 sec |
| Z88DK/SDCC_NEW/MATH32| 4281 | 159,294,018 | 39.82 sec |

Notes:

* Hitech-C Z80 v7.80pl2 produces incorrect results on all optimization levels.
* SDCC's performance is hurt by a floating point package implemented in C.
* Unlabelled Z88DK/SCCZ80_CLASSIC rows are pre-v2.5 `-lm` (`genmath`). Unlabelled other Z88DK rows are pre-v2.5 newlib `-lm` (`math48`) unless labelled otherwise. A v2.5 `-lm` row is labelled MATH32.
* Unlabelled Z88DK/SDCC rows are pre-v2.5 newlib `-lm` (math48): a 48-bit library narrowed to the 4-byte value sdcc stores. A MATH32 row is 32-bit in the compiler and in the library.
* Z88DK/…/MATH32 uses the `math32` 32-bit IEEE-754 floating point package. Z88DK/…/MBF32 uses Microsoft 32-bit BASIC math. Classic math32 rows are TIMER-bounded remeasures from Sep 17, 2026. MBF32 rows are from Jul 2026. 80cc rows are Oct 15, 2026. The Z80 fasta row uses `-fframe-pointer`.

# n-Body

Model the orbits of Jovian planets, using the same simple symplectic-integrator. Thanks to Mark C. Lewis for suggesting this task.

Useful symplectic integrators are freely available, for example the HNBody Symplectic Integration Package.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	5633	| 1,594,771,948 | 6 min 38 sec    |
| Hitech-C Z80 v7.80 |	3736	| 1,600,543,903 | 6 min 40 sec    |
| IAR Z80 V4.06A     |	4084	| 2,331,516,019	| 9 min 43 sec    |
| SDCC	             |  7283	| 4,361,393,645	| 18 min 10 sec   |
| Z88DK/SCCZ80_CLASSIC|	4493	| 3,658,052,111	| 15 min 14 sec   |
| Z88DK/SCCZ80_NEW  |	__3363__	| 2,376,486,525	| 9 min 53 sec    |
| Z88DK/SDCC_CLASSIC|   4962	| 2,243,368,504	| 9 min 21 sec    |
| Z88DK/SDCC_NEW    |   4186	| 2,245,295,168	| 9 min 21 sec    |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 4729 | 1,849,800,062 | 7 min 42 sec |
| Z88DK/SCCZ80_CLASSIC/MBF32| 4956 | 1,835,079,611 | 7 min 39 sec |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 6836 | 1,488,228,803 | 6 min 12 sec |
| Z88DK/80CC_CLASSIC/8085/MATH32| 7629 | __1,460,762,215__ | __6 min 5 sec__ |
| Z88DK/SCCZ80_CLASSIC/MATH32| 5897 | 808,246,253 | 3 min 22 sec |
| Z88DK/80CC_CLASSIC/MATH32| 6859 | __800,805,511__ | __3 min 20 sec__ |
| Z88DK/SCCZ80_NEW/MATH32| 5052 | 807,783,742 | 3 min 22 sec |
| Z88DK/SDCC_CLASSIC/MATH32| 6821 | 860,188,405 | 3 min 35 sec |
| Z88DK/SDCC_NEW/MATH32| 6071 | 863,265,069 | 3 min 36 sec |

Notes:

* SDCC's performance is hurt by a floating point package implemented in C.
* Unlabelled Z88DK/SCCZ80_CLASSIC rows are pre-v2.5 `-lm` (`genmath`). Unlabelled other Z88DK rows are pre-v2.5 newlib `-lm` (`math48`). A v2.5 `-lm` row is labelled MATH32.
* Unlabelled Z88DK/SDCC rows are pre-v2.5 newlib `-lm` (math48): a 48-bit library narrowed to the 4-byte value sdcc stores. A MATH32 row is 32-bit in the compiler and in the library.
* Classic MATH32 and MBF32 rows are TIMER-bounded remeasures (math32 from Sep 17, 2026, MBF32 from Jul 2026). 80cc rows are Oct 15, 2026. The Z80 n-body row uses the stack pointer.
* Z88DK/SCCZ80_NEW/MATH32 uses math32 (Sep 17, 2026 TIMER).

# Pi

Pi.c computes pi to 800 decimal places. It is based on an implementation found at crypto.stanford.edu.

Pi.c measures 32-bit integer math performance. The computation can make good use of ldiv() but not all compilers supply this function so the program is run with and without ldiv() for comparison purposes.

Z88DK's new C library has a fast integer math option so the table below shows results for it as well as the normal build using the small integer math option.

The first set of numbers are without the use of __ldiv()__ and the second with using __ldiv()__.

|                      |Size  | Z80 Cycles    |Wall Clock @4Mhz| Size | Z80 Cycles    | Wall Clock @4MHz
|----------------------|------|---------------|----------------|------|---------------|---------------|
| Hitech-C CPM v3.09   | 8342 | 5,532,347,800 | 23 min 03 sec  |      |               |               |
| Hitech-C Z80 v7.80   | 6593 | 5,528,979,464 | 23 min 02 sec  | 6728 | 5,892,567,264 | 24 min 33 sec |
| IAR Z80 V4.06A       | 6789 | 8,762,223,085 | 36 min 31 sec  | 7006 | 8,799,503,282 | 36 min 40 sec |
| SDCC                 | 6598 | 7,218,092,827 | 30 min 05 sec  |      |               |               |
| Z88DK/SCCZ80_CLASSIC/8085 | 7390 | 1,922,636,057 | 8 min 1 sec |  |           |               |
| Z88DK/SCCZ80_CLASSIC | 7252 | 1,992,348,390 | 8 min 18 sec  |      |               |               |
| Z88DK/80CC_CLASSIC/8085 | 7398 | __1,911,764,319__ | __7 min 58 sec__ |   |           |               |
| Z88DK/80CC_CLASSIC   | 7236 | 1,968,985,581 | 8 min 12 sec  |      |               |               |
| Z88DK/SCCZ80_NEW     | __6269__ | 4,012,440,735 | 16 min 43 sec  | 6182 | 2,576,381,983 | 10 min 44 sec |
| Z88DK/SCCZ80_NEW_FAST| 8999 | __1,696,878,309__ | __7 min 04 sec__ | 9131 | __1,301,832,933__ | __5 min 25 sec__ |
| Z88DK/SDCC_CLASSIC   | 7175 | 4,012,863,322 | 16 min 43 sec  |      |               |               |
| Z88DK/SDCC_NEW       | 6298 | 4,010,854,332 | 16 min 43 sec | 6395 | 2,563,247,380 | 10 min 41 sec |
| Z88DK/SDCC_NEW_FAST  | 9021 | 1,740,634,644 | 7 min 15 sec   | 9109 | 1,312,921,068 | 5 min 28 sec  |

Notes:

* Although HITECH-C Z80 v7.80 supplies ldiv(), it still performs two divisions to get quotient and remainder.
* SDCC's performance is hurt by having its 32-bit math routines implemented in C.
* Z88DK's small integer math library demotes long multiplies to integer where possible.
* Z88DK's fast integer math library is able to reduce most 32-bit divides to 16-bit divides. The loop unrolling option is not enabled.

# Sieve of Eratosthenes (Prime Numbers)

Sieve.c finds all the prime numbers in [2,7999]. The algorithm is known as the [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes).

This is a popular benchmark for small machine compilers because just about every compiler is able to compile it. As a benchmarking tool it's mainly measuring loop overhead.

|                    | SIZE | Z80 Cycles    | Wall Clock @4Mhz|
|--------------------|------|---------------|-----------------|
| Hitech-C CPM v3.09 | 10297| 7,916,099     | 1.9790 sec      |
| Hitech-C Z80 v7.80 | 8472 | 3,885,436     | 0.9713 sec      |
| IAR Z80 V4.06A     | 8772 | 3,714,152     | 0.9285 sec      |
| SDCC               | __8279__ | 4,218,689 | 1.0547 sec      |
| Z88DK/SCCZ80_CLASSIC/8085| 9151 | 4,674,469 | 1.1686 sec |
| Z88DK/SCCZ80_CLASSIC| 9185 | 4,769,143    | 1.1923 sec      |
| Z88DK/80CC_CLASSIC/8085| 9143 | __3,551,991__ | __0.8880 sec__ |
| Z88DK/80CC_CLASSIC | 9177 | __3,445,306__ | __0.8613 sec__ |
| Z88DK/SCCZ80_NEW  | 8362 | 4,957,733     | 1.2394 sec      |
| Z88DK/SDCC_CLASSIC| 9184 | 4,111,225     | 1.0278 sec      |
| Z88DK/SDCC_NEW    | 8316 | 3,679,114 | 0.9198 sec  |

Notes:

* Z88DK/SCCZ80 tries to generate small code by turning primitive compiler operations into subroutine calls. The additional call/ret overhead of these subroutine calls is significant in the small loop code and this is what hurts its performance in comparison to other compilers.

# Whetstone 1.2

Whetstone is a synthetic floating point benchmark. The benchmark package is available for download.

Floating point performance depends strongly on the number of mantissa bits in the float type.

|                     |Float Size|Mantissa| Bytes| Z80 Cycles | Wall Clock @4MHz | KWIPS |
|---------------------|----------|--------|------|------------|------------------|-------|
| Hitech-C CPM v3.09  | 32 | 24 | 9076  | 646,520,995   | 161.6302 sec | 6.1870 |
| Hitech-C Z80 v7.80  | 32 | 24 | 6919  | 614,748,605   | 153.6871 sec | 6.5067 |
| IAR Z80 V4.06A      | 32 | 24 | 6524  | 732,360,277   | 183.0901 sec | 5.4618 |
| SDCC                | 32 | 24 | 10364 | 1,850,296,726 | 462.5742 sec | 2.1618 |
| Z88DK/SCCZ80_CLASSIC| 48 | 40 | 6359  | 1,283,271,893 | 320.8179 sec | 3.1170 |
| Z88DK/SCCZ80_NEW    | 48 | 40 | __5362__ | 972,899,568 | 243.2248 sec | 4.1114 |
| Z88DK/SDCC_CLASSIC  | 32(48) | 24(40) | 7083 | 916,750,272 | 229.1876 sec | 4.3632 |
| Z88DK/SDCC_NEW      | 32(48) | 24(40) | 6176 | 912,560,516 | 228.1401 sec | 4.3833 |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 32 | 24 | 5959 | 548,321,291 | 137.0803 sec | 7.2950 |
| Z88DK/80CC_CLASSIC/8085/MBF32| 32 | 24 | 6312 | __543,592,857__ | __135.8982 sec__ | __7.3585__ |
| Z88DK/SCCZ80_CLASSIC/MBF32| 32 | 24 | 6206 | 544,395,320 | 136.0988 sec | 7.3476 |
| Z88DK/80CC_CLASSIC/MBF32| 32 | 24 | 6752 | 541,237,337 | 135.3093 sec | 7.3905 |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 32 | 24 | 11764 | 642,569,364 | 160.6423 sec | 6.2250 |
| Z88DK/80CC_CLASSIC/8085/MATH32| 32 | 24 | 12106 | 639,193,330 | 159.7983 sec | 6.2579 |
| Z88DK/SCCZ80_CLASSIC/MATH32| 32 | 24 | 10266 | 356,479,503 | 89.1199 sec | 11.2208 |
| Z88DK/80CC_CLASSIC/MATH32| 32 | 24 | 10782 | __352,030,380__ | __88.0076 sec__ | __11.3626__ |
| Z88DK/SCCZ80/MATH32| 32 | 24 | 9435 | 356,445,903 | 89.1115 sec | 11.2219 |
| Z88DK/SDCC_CLASSIC/MATH32| 32 | 24 | 11014 | 364,117,796 | 91.0294 sec | 10.9855 |
| Z88DK/SDCC/MATH32| 32 | 24 | 10217 | 360,608,050 | 90.1520 sec | 11.0924 |

Notes:

* Hitech-C CPM v3.09 produces some results with some error in the third decimal position.
* SDCC's performance is hurt by a floating point package implemented in C.
* Unlabelled Z88DK/SCCZ80_CLASSIC rows are pre-v2.5 `-lm` (`genmath`). Unlabelled other Z88DK rows are pre-v2.5 newlib `-lm` (`math48`). A v2.5 `-lm` row is labelled MATH32.
* Z88DK/SCCZ80_CLASSIC/MATH32 and /8085/MATH32 are classic `+test` TIMER results (Sep 17, 2026). 80cc rows are Oct 15, 2026. The Z80 whetstone rows use the stack pointer.
* Z88DK/SCCZ80/MATH32 is newlib math32 (Sep 17, 2026 TIMER).
* Unlabelled Z88DK/SDCC rows are pre-v2.5 newlib `-lm` (math48): a 48-bit library narrowed to the 4-byte value sdcc stores. A MATH32 row is 32-bit in the compiler and in the library.
* Z88DK/…/MBF32 uses the Microsoft 32-bit BASIC math package (Jul 2026 TIMER remeasures).
