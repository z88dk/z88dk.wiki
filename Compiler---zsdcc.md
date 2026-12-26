# zsdcc

zsdcc is SDCC as z88dk builds it. Select it with `-compiler=sdcc`. The program is `z88dk-zsdcc`.

On a newlib target the usual clib is `-clib=sdcc_iy` or `-clib=sdcc_ix`. zsdcc is the Z80-class compiler. It is not the path for a classic 8080, 8085, or vm1 product. Use sccz80 or 80cc there. zcc passes `-msm83` to zsdcc for gbz80.

Choose it from [Which C compiler?](Compilers). The tool page is [Tool — zsdcc](Tool---zsdcc). CPU rows are on [Compiler support](Compiler-support).

## z80-bench feature rows

Source: [z80-bench](https://zlfn.github.io/z80-bench/), run `2026-12-25`, z88dk `b73e29afe1`. The zsdcc version string on that run is `v28073-b73e29afe1-20261225`. Preset `speed`. CPU Z80. Manual rows were checked on 2026-12-17 at `v27856-d45ff2f4fb`.

The column is z88dk's zsdcc, not upstream SDCC. Preprocessor rows are `z88dk-ucpp` on that path. This page does not copy cycle counts.

Checked rows only. "Works" includes a failure the bench marks as not a violation.

| Standard | Works | Not supported | Wrong result |
|----------|------:|--------------:|-------------:|
| C99 | 17 | 6 | 1 |
| C11 | 5 | 1 | 0 |
| C23 | 28 | 13 | 1 |
| C2y | 19 | 6 | 2 |

Wrong results on that run:

- C99 compound literals.
- C23 `nullptr`.
- C2y anonymous structure or union initialisation.
- C2y generic replacement (quasi-literals).

C99 is not supported for enhanced arithmetic types, variable-length arrays, variably modified types, an implicit `return 0` in `main`, `inline` functions, and `_Pragma`. On the 2026-12-25 bench build, universal character names in identifiers work. A local zsdcc built without libu8ident rejects them. sccz80 rejects those identifiers.

C11 `_Thread_local` is not supported. Alignment is counted as working. The bench note says the implementation has no alignment above 1.

The 13 unsupported C23 rows are attribute spellings, unnamed parameters, variably modified types, the new keyword spellings, and a variadic-list relaxation. `_BitInt` works on this run. 80cc rejects `_BitInt`.

The full matrix is the bench page.
