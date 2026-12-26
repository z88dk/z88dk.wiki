# sccz80

sccz80 is the default C compiler for a classic z88dk build. `zcc` runs it when you do not pass `-compiler=`. The program is `z88dk-sccz80`.

The compiler reads C and emits assembly in one pass. It has no intermediate representation and no register allocator. Locals are stack slots. The architecture is [sccz80 Architecture Guide](https://github.com/z88dk/z88dk/blob/master/src/sccz80/sccz80%20Architecture%20Guide.md). Section 3b of that guide names the architectural and ABI gaps that remain. Section 3a rejects variable-length arrays, variably modified types, and compound literals.

Choose it from [Which C compiler?](Compilers). Command help is [Tool — sccz80](Tool---sccz80).

## Language on this tree

The tree accepts C90, with the gaps in the next section. It also accepts designated initialisers, an omitted `?:` middle, named loops, `_Generic`, `typeof`, hex floats, an empty `{}`, `nullptr`, and `_Bool`.

A stored non-zero `_Bool` becomes 1. `long double` is `double`. A wide literal uses the prefix `L` and a 16-bit code unit. `sizeof(L'A')` is 2.

Falling off the end of `int main` returns 0. `__STDC_VERSION__` stays `199901L`. `__STDC_NO_VLA__`, `__STDC_NO_ATOMICS__`, `__STDC_NO_COMPLEX__`, and `__STDC_NO_THREADS__` are 1. `-std=` does not change sccz80.

`typeof_unqual` is an ordinary identifier. A file-scope `_Static_assert` is rejected. A statement `_Static_assert` is accepted. A variable-length array is a fatal error.

## Gaps that remain

These points were compiled or run on this tree with `zcc +test -compiler=sccz80` and `z88dk-ticks -mz80`.

- A function that returns a struct or a union returns a pointer in `HL`. The compiler warns and converts the type. Assigning that call to a struct is an error.
- `auto` and `register` after the type word are names. `register int x` is still storage. Headers in the tree use `register` as a name.
- A universal character name in an identifier is rejected. The same escape in a character or string is accepted as UTF-8 bytes.
- A non-static `inline` function is an external definition in that file. Two such files fail at link. `static inline` stays local.
- A second partial designator for one member is an error. One chain, such as `.a.x`, is accepted. A repeated full designator replaces the earlier value when neither designator is a chain. In either order, the compiler rejects a partial designator and a full designator for one member.
- `<tgmath.h>`, `<fenv.h>`, and `<complex.h>` are not in the include tree. `_Complex` is rejected.
- Classic `stdarg` does not follow ISO rules. In `two(int a, int b, ...)`, the call `two(11, 22, 1, 2, 3, -1)` makes `a` read 3 and `b` read -1. The first `va_arg` reads 22.

A call through `(*pp)()` returns the callee result. A `__z88dk_fastcall` function pointer passes a signed char through to the callee.

## z80-bench feature rows

Source: [z80-bench](https://zlfn.github.io/z80-bench/), run `2026-12-25`, z88dk `b73e29afe1`. Preset `speed`. CPU Z80. Manual rows were checked on 2026-12-17 at `v27856-d45ff2f4fb`.

The column is a zcc build of sccz80. Preprocessor rows are `z88dk-ucpp` on that path. The run is older than parts 1 to 4 of the C90 work. Where a note below names this tree, the probe wins.

Checked rows only. A feature the page does not run or check by hand is omitted. "Works" includes a failure the bench marks as not a violation.

| Standard | Works | Not supported | Wrong result |
|----------|------:|--------------:|-------------:|
| C99 | 20 | 4 | 0 |
| C11 | 3 | 3 | 0 |
| C23 | 13 | 29 | 0 |
| C2y | 8 | 19 | 0 |

C99 is not supported for universal character names in identifiers, variable-length arrays, variably modified types, and compound literals.

C11 is not supported for `_Static_assert`, alignment, and `_Thread_local` on that run. This tree still rejects a file-scope `_Static_assert` and still accepts the statement form.

The C23 probe `typeof` and `typeof_unqual` failed as one row. This tree accepts `typeof` and `__typeof__`. It rejects `typeof_unqual`.

The C99 `inline` row passed. This tree still emits an external definition for a non-static inline function.

C23 rows that work on that run include labels before declarations, binary constants, empty initialisers, and fixed enum types. They also include `nullptr`, `#embed`, `#elifdef`, `#warning`, `__has_include`, and `__VA_OPT__`. `__has_c_attribute` answers that `nodiscard` is absent. Support for an attribute is optional, so the bench counts that row as working.

The other checked C23 and C2y rows are on the bench page.
