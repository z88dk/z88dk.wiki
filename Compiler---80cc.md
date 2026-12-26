# 80cc

80cc is z88dk's second C compiler. Select it with `-compiler=80cc`. The program is `z88dk-80cc`.

The default language is C23. Where the CPU has `IX`, the default frame is `IX`. The compiler can render a function against the stack pointer when that result is smaller or faster. The language list is [80cc C23 notes](https://github.com/z88dk/z88dk/blob/master/doc/80cc_c23.md). Opt-out names are in [OPTIONS.md](https://github.com/z88dk/z88dk/blob/master/src/80cc/OPTIONS.md).

Choose it from [Which C compiler?](Compilers). Command help is [Tool — 80cc](Tool---80cc).

## Language on this tree

`__STDC_NO_VLA__`, `__STDC_NO_ATOMICS__`, `__STDC_NO_COMPLEX__`, and `__STDC_NO_THREADS__` are 1. `-std=` is forwarded. Without `-std=`, the version macro is `202311L`.

[Compiler support](Compiler-support) still lists these absences. They are variable-length arrays, `_BitInt`, explicit `_Float32` and `_Float64`, `_Atomic`, and `_Complex`.

A typed `__z88dk_fastcall` pointer passes a signed char. The call `idf(-2)` and the same call through the pointer both return -2 on this tree.

Classic `stdarg` matches sccz80 on the locked call. `two(11, 22, 1, 2, 3, -1)` makes `a` read 3, `b` read -1, and the first `va_arg` read 22.

## z80-bench feature rows

Source: [z80-bench](https://zlfn.github.io/z80-bench/), run `2026-12-25`, z88dk `b73e29afe1`. Preset `speed`. CPU Z80. Manual rows were checked on 2026-12-17 at `v27856-d45ff2f4fb`.

The column is a zcc build of 80cc. Preprocessor rows are `z88dk-ucpp` on that path. The bench card text on that date says "Part of C90". This tree's default is C23. The card text is behind the tree.

Checked rows only. "Works" includes a failure the bench marks as not a violation.

| Standard | Works | Not supported | Wrong result |
|----------|------:|--------------:|-------------:|
| C99 | 21 | 3 | 0 |
| C11 | 6 | 0 | 0 |
| C23 | 38 | 4 | 0 |
| C2y | 22 | 5 | 0 |

C99 is not supported for universal character names in identifiers, variable-length arrays, and variably modified types. Compound literals work on this run. sccz80 rejects them.

C23 is not supported for `_BitInt`, the `_BitInt` constant suffix, variably modified types, and one variadic-list relaxation.

C2y is not supported for `alignof` of an incomplete array. It is also not supported for a bit-precise enum underlying type. Three manual rows also fail. They are Slay Some Earthly Demons I, Slay Some Earthly Demons VIII, and composite types.

One C23 removal-of-unprototyped-declarations row warns and is counted as working. The bench treats that warning as not a violation.

The full matrix is the bench page.
