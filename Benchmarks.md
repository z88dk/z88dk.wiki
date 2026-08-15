# Benchmark Strategy

In all cases a simple compile is done to verify the programs generate correct results. Then the programs are compiled for a minimal target `+test` that eliminates as much unnecessary code as possible; this includes elimination of stdio and as many device drivers as possible. Total program size is recorded (this includes the `CODE`, `DATA` and `BSS` sections but does not include the stack) and the execution time is measured by ticks. `z88dk-ticks` is a command line z80 emulator that comes with z88dk and can measure execution time of program fragments exactly.

In the tables below, the best **speed** result (lowest cycle count / wall clock, or highest KWIPS for Whetstone) is shown in **bold** separately for the **z80** and **8085** categories when both are present. **math16**, **z180**, and **z80n** rows are listed for comparison but are not bolded for speed. Smallest **SIZE** remains a single overall figure where bolded.

**math32 / math16 TIMER refresh (Aug 15, 2026):** classic and newlib math32 rows (and math32 sccz80/80cc) remeasured from `support/benchmarks` TIMER recipes. Spectral math16 TIMER uses pure `--math16` (after `eval_A` `(DOUBLE)` cast). Remeasured zsdcc rows used **zsdcc 4.5.0 #15242** (tree build Jul 2026); older zsdcc `#NNNN` tags on non-math32/math16 RESULT rows are historical.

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

sdcc 4.2.0 r13131 (Linux)
sdcc is a current open source C cross compiler targeting several small CPUs including the z80. Its primary feature is that it supports a large subset of modern C standards (C89, C99, C11, C23).<br>In these tests the new register based calling convention `__sdcccall(1)` is enabled.

## Z88DK/SCCZ80_CLASSIC

z88dk's native C compiler sccz80 using the classic C library in z88dk. sccz80 is a derivative of small C with most small C limitations eliminated. Its primary feature is a comprehensive (classic) C library written in assembly language.<br>Rows labelled `/8085` were built with `-clib=8085` and timed with `z88dk-ticks -m8085` (Jul–Aug 2026).

## Z88DK/80CC_CLASSIC

z88dk's experimental 80cc C compiler using the classic C library (Jul–Aug 2026). Rows labelled `/8085` use `-clib=8085` and `z88dk-ticks -m8085`. Only TIMER-validated results with correct program output are listed.

## Z88DK/SDCC_CLASSIC

(Nightly build 10 March 2022) sdcc 4.2.0 r13131 is used to translate C code with z88dk supplying its (classic) C library and startup code for targets.<br>In these tests the traditional calling conventions `__sdcccall(0)`, with `__z88dk_callee` and `__z88dk_fastcall`, are enabled.

## Z88DK/SCCZ80_NEW

(Nightly build 28 April 2021) z88dk's native C compiler sccz80 using the new C library in z88dk. sccz80 is a derivative of small C with most small C limitations eliminated. Its primary feature is a comprehensive (new) C library written in assembly language.

## Z88DK/SDCC_NEW

(Nightly build 10 March 2022) sdcc 4.2.0 r13131 is used to translate C code with z88dk supplying its (new) C library and startup code for targets.<br>In these tests the traditional calling conventions `__sdcccall(0)`, with `__z88dk_callee` and `__z88dk_fastcall`, are enabled.

# Binary-Trees

The purpose of this benchmark is to verify that malloc/free function trouble free and to measure the speed of malloc/free with allocations done in the context of constructing binary trees.

The work is to create binary trees - composed only of tree nodes all the way down-to depth 0, before any of those nodes are GC'd - using at-minimum the number of allocations of Jeremy Zerfas's C program. Don't optimize away the work.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	5821	| 298,416,076  	| 74.60 sec       |
| Hitech-C Z80 v7.80 |	4247	| 240,336,355	| 60.09 sec       |
| IAR Z80 V4.06A     |	4525	| 7,358,336,547	| 30 min 40 sec   |
| SDCC	             |  7158	| 188,126,191	| 47.03 sec       |
| Z88DK/SCCZ80_CLASSIC|	3800    | __145,563,150__	| __36.39 sec__       |
| Z88DK/SCCZ80_CLASSIC/8085| 3609 | __127,055,600__ | __31.76 sec__ |
| Z88DK/SCCZ80_NEW  |	2711	| 6,582,763,903	| 27 min 25 sec   |
| Z88DK/SDCC_CLASSIC|   3536	| 150,118,736	| 37.52 sec       |
| Z88DK/SDCC_NEW    | __2689__	| 6,576,349,618	| 27 min 24 sec   |

Notes:

* NEW library [Issue #113](https://github.com/z88dk/z88dk/issues/113) Library optimization for fast realloc causes slow free block search when a thousand blocks are allocated in this benchmark.
* IAR is likely implementing a heap similar to z88dk's new c library where an emphasis is placed on the speed of realloc().
* Z88DK/SCCZ80_CLASSIC/8085 uses classic mbf32 (Jul 2026).

# Dhrystone 2.1

Dhrystone was a common synthetic benchmark for measuring the integer performance of compilers in the 1980s until more modern benchmarks replaced it. It attempts to simulate typical programs by executing a set of statements statistically determined from common programs in the wild.

The benchmark package is available for download.

|                   | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| DHRYSTONES/S| DMIPS  |
|-------------------|-----------|---------------|-----------------|-------------|--------|
|Hitech-C CPM v3.09 | 8988	| 356,235,065	| 89.06 sec	| 224.57	| 0.1278 |
|Hitech-C Z80 v7.80 | 7002	| 280,100,135	| 70.02 sec	| 285.61	| 0.1625 |
|IAR Z80 V4.06A     | 7371	| 306,860,580	| 76.72 sec	| 260.70	| 0.1484 |
|SDCC              | __6825__ | __225,522,684__ | __56.38 sec__ | __354.73__ | 0.2019 |							
|Z88DK/SDCC_CLASSIC | 7882	| 251,880,052	| 62.97 sec	| 317.61	| 0.1808 |
|Z88DK/SDCC_NEW     | 7072	| 254,720,052	| 63.68 sec	| 314.07	| 0.1787 |

Notes:

* Hitech-C Z80 v7.80 must be compiled with global optimizer set to two; higher causes the program to hang.
* Dhrystone 2.1 is deprecated because optimizing compilers can eliminate redundant statements that were intended to add to execution time. However many z80-era compilers ran this benchmark so it is also available in the z88dk repository.

# Fannkuch

The fannkuch benchmark is defined by programs in Performing Lisp Analysis of the FANNKUCH Benchmark, Kenneth R. Anderson and Duane Rettig. FANNKUCH is an abbreviation for the German word Pfannkuchen, or pancakes, in analogy to flipping pancakes. The conjecture is that the maximum count is approximated by n*log(n) when n goes to infinity.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	2771	| 56,614,856  	| 14.15 sec       |
| Hitech-C Z80 v7.80 |	__868__	| __51,982,515__	| __12.99 sec__   |
| IAR Z80 V4.06A     |	1347	| 56,708,022	| 14.18 sec       |
| SDCC	             |  962	| 57,325,388	| 14.33 sec       |
| Z88DK/SCCZ80_CLASSIC|	1763	| 75,381,296	| 18.84 sec       |
| Z88DK/SCCZ80_CLASSIC/8085| 1719 | __67,749,895__ | __16.94 sec__ |
| Z88DK/80CC_CLASSIC| 2345 | 88,892,408 | 22.22 sec |
| Z88DK/80CC_CLASSIC/8085| 1984 | 77,390,398 | 19.35 sec |
| Z88DK/SCCZ80_NEW  |	957	| 77,386,481	| 19.35 sec       |
| Z88DK/SDCC_CLASSIC|   1304	| 59,756,269	| 14.94 sec       |
| Z88DK/SDCC_NEW    |   1070	| 56,090,095	| 14.02 sec       |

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
| SDCC               | 5835 | 373,202,979   | 93.30 sec       |
| Z88DK/SCCZ80_CLASSIC| 3291 | 243,021,012  | 60.76 sec       |
| Z88DK/SCCZ80_CLASSIC/MBF32| 4796 | 165,734,164 | 41.43 sec |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 4811 | 194,305,817 | 48.58 sec |
| Z88DK/SCCZ80_CLASSIC/MATH32| 4305 | __122,937,964__ | __30.73 sec__ |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 5211 | __185,985,608__ | __46.50 sec__ |
| Z88DK/80CC_CLASSIC/MATH32| 5326 | 151,392,422 | 37.85 sec |
| Z88DK/80CC_CLASSIC/8085/MATH32| 6113 | 260,585,004 | 1 min 5 sec |
| Z88DK/SCCZ80_NEW  | __2998__ | 204,281,085 | 51.07 sec       |
| Z88DK/SCCZ80_NEW/MATH32| 3510 | 122,938,566 | 30.73 sec |
| Z88DK/SDCC_CLASSIC/MATH32| 4890 | 159,271,449 | 39.82 sec |
| Z88DK/SDCC_CLASSIC| 3583 | 248,331,410   | 62.08 sec       |
| Z88DK/SDCC_NEW    | 3171 | 245,055,005   | 61.26 sec       |
| Z88DK/SDCC_NEW/MATH32| 5167 | 244,074,595 | 1 min 1 sec |

Notes:

* Hitech-C Z80 v7.80pl2 produces incorrect results on all optimization levels.
* SDCC's performance is hurt by a floating point package implemented in C.
* Z88DK/SCCZ80_CLASSIC uses the `genmath` float library while the other Z88DK compiles use `math48` unless labelled otherwise.
* Z88DK/SDCC uses a 48-bit float internally but this is converted to 32-bit at the compiler-library interface since sdcc only understands a 32-bit float type.
* Z88DK/…/MATH32 uses the `math32` 32-bit IEEE-754 floating point package; Z88DK/…/MBF32 uses Microsoft 32-bit BASIC math. Classic math32 / mbf32 / 80cc rows are TIMER-bounded remeasures (math32 Aug 15, 2026; mbf32 Jul 2026).

# n-Body

Model the orbits of Jovian planets, using the same simple symplectic-integrator. Thanks to Mark C. Lewis for suggesting this task.

Useful symplectic integrators are freely available, for example the HNBody Symplectic Integration Package.

|                    | SIZE	| Z80 Cycles    | Wall Clock @4Mhz| 
|--------------------|----------|---------------|-----------------|
| Hitech-C CPM v3.09 |	5633	| 1,594,771,948 | 6 min 38 sec    |
| Hitech-C Z80 v7.80 |	3736	| 1,600,543,903 | 6 min 40 sec    |
| IAR Z80 V4.06A     |	4084	| 2,331,516,019	| 9 min 43 sec    |
| SDCC	             |  7141	| 3,163,137,393	| 13 min 11 sec   |
| Z88DK/SCCZ80_CLASSIC|	4493	| 3,658,052,111	| 15 min 14 sec   |
| Z88DK/SCCZ80_CLASSIC/MBF32| 4956 | 1,835,079,611 | 7 min 39 sec |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 4729 | 1,849,800,062 | 7 min 42 sec |
| Z88DK/SCCZ80_CLASSIC/MATH32| 5876 | __797,460,656__ | __3 min 19 sec__ |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 6887 | 1,526,138,871 | 6 min 22 sec |
| Z88DK/80CC_CLASSIC/MATH32| 8039 | 809,194,132 | 3 min 22 sec |
| Z88DK/80CC_CLASSIC/8085/MATH32| 8871 | __1,519,413,292__ | __6 min 20 sec__ |
| Z88DK/SCCZ80_CLASSIC/MATH16| 4248 | 295,642,916 | 1 min 14 sec |
| Z88DK/SCCZ80_CLASSIC/8085/MATH16| 4024 | 344,383,717 | 1 min 26 sec |
| Z88DK/SCCZ80_NEW  |	__3363__	| 2,376,486,525	| 9 min 53 sec    |
| Z88DK/SCCZ80_NEW/MATH32| 5017 | 804,375,285 | 3 min 21 sec |
| Z88DK/SCCZ80_NEW/MATH16| 3431 | 295,697,456 | 1 min 14 sec |
| Z88DK/SDCC_CLASSIC|   5246	| 2,253,709,929	| 9 min 23 sec    |
| Z88DK/SDCC_CLASSIC/MATH32| 6597 | 843,047,242 | 3 min 31 sec |
| Z88DK/SDCC_NEW    |   4332	| 2,247,889,896	| 9 min 22 sec    |
| Z88DK/SDCC_NEW/MATH32| 6221 | 979,455,792 | 4 min  5 sec |

Notes:

* SDCC's performance is hurt by a floating point package implemented in C.
* Z88DK/SCCZ80_CLASSIC uses the `genmath` float library while the other Z88DK compiles use `math48`.
* Z88DK/SDCC uses a 48-bit float internally but this is converted to 32-bit at the compiler-library interface since sdcc only understands a 32-bit float type.
* Classic MATH32 / MATH16 / MBF32 / 8085 rows are TIMER-bounded remeasures (math32 Aug 15, 2026; math16 Aug 10, 2026; mbf32 Jul 2026).
* Z88DK/SCCZ80_NEW/MATH32 and /MATH16 use the math32 / math16 packages (Aug 15, 2026 TIMER).
* math16 rows are listed for comparison and are not bolded for speed.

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
| SDCC                 | 6591 | 6,649,404,381 | 27 min 42 sec  |      |               |               |
| Z88DK/SCCZ80_CLASSIC | 7154 | 4,028,061,102 | 16 min 47 sec  |      |               |               |
| Z88DK/SCCZ80_CLASSIC/8085 | 7295 | __7,380,146,447__ | __30 min 45 sec__ |  |           |               |
| Z88DK/80CC_CLASSIC   | 7575 | 4,197,516,586 | 17 min 29 sec  |      |               |               |
| Z88DK/80CC_CLASSIC/8085 | 7745 | 7,569,463,213 | 31 min 32 sec |   |           |               |
| Z88DK/SCCZ80_NEW     | 6269 | 4,012,440,735 | 16 min 43 sec  | 6182 | 2,576,381,983 | 10 min 44 sec |
| Z88DK/SCCZ80_NEW_FAST| 8999 | __1,696,878,309__ | __7 min 04 sec__ | 9131 | __1,301,832,933__ | __5 min 25 sec__ |
| Z88DK/SDCC_CLASSIC   | 6600 | 4,169,137,078 | 17 min 22 sec  |      |               |               |
| Z88DK/SDCC_NEW       | __6246__ | 4,067,517,071 | 16 min 57 sec | 6388 | 2,609,489,119 | 10 min 52 sec |
| Z88DK/SDCC_NEW_FAST  | 8997 | 1,756,864,232 | 7 min 19 sec   | 9097 | 1,339,849,656 | 5 min 35 sec  |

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
| SDCC               | __8278__ | 4,219,481 | 1.0548 sec      |
| Z88DK/SCCZ80_CLASSIC| 9185 | 4,769,143    | 1.1923 sec      |
| Z88DK/SCCZ80_CLASSIC/8085| 9151 | __4,674,469__ | __1.1686 sec__ |
| Z88DK/80CC_CLASSIC | 9295 | 6,560,973     | 1.6402 sec      |
| Z88DK/80CC_CLASSIC/8085| 9221 | 5,607,379 | 1.4018 sec |
| Z88DK/SCCZ80_NEW  | 8362 | 4,957,733     | 1.2394 sec      |
| Z88DK/SDCC_CLASSIC| 9177 | 4,110,873     | 1.0277 sec      |
| Z88DK/SDCC_NEW    | 8315 | __3,665,494__ | __0.9163 sec__  |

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
| SDCC                | 32 | 24 | 10935 | 1,491,668,242 | 372.9170 sec | 2.6816 |
| Z88DK/SCCZ80_CLASSIC| 48 | 40 | 6359  | 1,283,271,893 | 320.8179 sec | 3.1170 |
| Z88DK/SCCZ80_NEW    | 48 | 40 | __5362__ | 972,899,568 | 243.2248 sec | 4.1114 |
| Z88DK/SCCZ80_CLASSIC/MBF32| 32 | 24 | 6206 | 544,395,320 | 136.0988 sec | 7.3476 |
| Z88DK/SCCZ80_CLASSIC/8085/MBF32| 32 | 24 | 5959 | 548,321,291 | 137.0803 sec | __7.2950__ |
| Z88DK/80CC_CLASSIC/MBF32| 32 | 24 | 10122 | 558,782,473 | 139.6956 sec | 7.1584 |
| Z88DK/80CC_CLASSIC/8085/MBF32| 32 | 24 | 9670 | 561,486,320 | 140.3716 sec | 7.1240 |
| Z88DK/SCCZ80_CLASSIC/MATH32| 32 | 24 | 9978 | __361,935,794__ | __90.4839 sec__ | __11.0517__ |
| Z88DK/80CC_CLASSIC/MATH32| 32 | 24 | 12530 | 368,538,024 | 92.1345 sec | 10.8537 |
| Z88DK/SCCZ80_CLASSIC/8085/MATH32| 32 | 24 | 11581 | 663,627,145 | 165.9068 sec | 6.0275 |
| Z88DK/80CC_CLASSIC/8085/MATH32| 32 | 24 | 13988 | 667,692,507 | 166.9231 sec | 5.9908 |
| Z88DK/SCCZ80/MATH32| 32 | 24 | 9151 | 366,266,299 | 91.5666 sec | 10.9210 |
| Z88DK/SDCC_CLASSIC  | 32(48) | 24(40) | 7588 | 920,781,972 | 230.1954 sec | 4.3441 |
| Z88DK/SDCC_CLASSIC/MATH32| 32 | 24 | 10592 | 369,951,886 | 92.4880 sec | 10.8122 |
| Z88DK/SDCC_NEW      | 32(48) | 24(40) | 6221 | 914,412,771 | 228.6031 sec | 4.3743 |
| Z88DK/SDCC/MATH32| 32 | 24 | 9963 | 520,667,516 | 130.1669 sec | 7.6824 |

Notes:

* Hitech-C CPM v3.09 produces some results with some error in the third decimal position.
* SDCC's performance is hurt by a floating point package implemented in C.
* Z88DK/SCCZ80_CLASSIC uses the `genmath` float library while the other Z88DK compiles use `math48`.
* Z88DK/SCCZ80_CLASSIC/MATH32 and /8085/MATH32 are classic `+test` TIMER results (Aug 15, 2026).
* Z88DK/SCCZ80/MATH32 is newlib math32 (Aug 15, 2026 TIMER). Z88DK/SDCC_CLASSIC/MATH32 and Z88DK/SDCC/MATH32 are unchanged (Aug 10, 2026; zsdcc **4.5.0 #15242**).
* Z88DK/SDCC uses a 48-bit float internally but this is converted to 32-bit at the compiler-library interface since sdcc only understands a 32-bit float type.
* Z88DK/…/MBF32 uses the Microsoft 32-bit BASIC math package (Jul 2026 TIMER remeasures).
