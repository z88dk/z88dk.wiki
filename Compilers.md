# Which C compiler?

z88dk drives C through **`zcc`**. You pick a **compiler** and a **library world** (classic or newlib). The two choices travel together.

## Quick decision

| Need | Prefer | How |
|------|--------|-----|
| First classic program, widest CPUs (incl. 8080/8085/vm1/gbz80) | **sccz80** | Default for most classic recipes |
| Z80-class target, heavier C, optimising compiler | **zsdcc** | Classic: `-compiler=sdcc` Newlib: `-clib=sdcc_iy` or `-clib=sdcc_ix` |
| A/B codegen vs sccz80, classic-compatible link | **80cc** | `-compiler=80cc` |
| Pick the smaller or faster body per function (sccz80 vs 80cc) | **multi** | `-compiler=multi` |
| LLVM / ez80-clang experiments | **ez80clang** | Only if this tree’s `zcc` accepts it; experimental |

Always state **CPU**, **library world**, and **compiler** together.

## sccz80 (`z88dk-sccz80`)

| | |
|--|--|
| **Role** | Native z88dk C compiler (Small-C lineage, extended) |
| **Select** | Default for most classic CLIB recipes and newlib `-clib=new` |
| **Why** | Broad CPU coverage with classic libraries. Stable day-to-day default. Strong fit to hand-written asm libraries |
| **Standards** | C90 is accepted, apart from the gaps on [sccz80](Compiler---sccz80). Also accepted are designated initialisers, an omitted `?:` middle, named loops, `_Generic`, `typeof`, hex floats, an empty `{}`, `nullptr`, and `_Bool`. Falling off the end of `int main` returns 0. `__STDC_VERSION__` stays `199901L`. `__STDC_NO_VLA__`, `__STDC_NO_ATOMICS__`, `__STDC_NO_COMPLEX__`, and `__STDC_NO_THREADS__` are 1. It is not a full C11 or C23 compiler. The notes are [80cc C23 notes](https://github.com/z88dk/z88dk/blob/master/doc/80cc_c23.md) |
| **Direct help** | `z88dk-sccz80 -h` |
| **Truth** | `src/sccz80/`, `bin/z88dk-sccz80` |

## zsdcc (`z88dk-zsdcc`)

| | |
|--|--|
| **Role** | Patched SDCC for the z88dk toolchain |
| **Select** | `-clib=sdcc_iy` or `-clib=sdcc_ix` on targets that define those CLIBs |
| **Why** | Stronger optimising C generation on **Z80-class** targets. Larger C language surface than sccz80 |
| **Limits** | Not the path for classic products that need **8080 / 8085 / vm1** as the CPU. Use sccz80 (or 80cc) there. zcc passes `-msm83` to zsdcc for gbz80 |
| **Library path note** | On many configs, `sdcc_iy` still links libraries from `lib/clibs/sdcc_ix` and defines `__SDCC_IX`. IY reservation is a **compiler** mode, not a separate library directory name. Read the target `lib/config/<name>.cfg` |
| **Truth** | `src/zsdcc/`, SDCC revision in changelog/README, `lib/` peephole rules |
| **Features** | [zsdcc feature rows](Compiler---zsdcc) from z80-bench |

### Example (verified)

```text
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi_sdcc
```

Produces `hi_sdcc_CODE.bin` in this tree (newlib CP/M).

## 80cc (`z88dk-80cc`)

| | |
|--|--|
| **Role** | z88dk's second native compiler (under development). Optimising.  |
| **Select** | `-compiler=80cc` on the `zcc` line |
| **Why** | Broad CPU coverage with classic libraries. Need to squeeze more performance/space for non z80 CPUs. |
| **CPUs** | Includes `-m8080`, `-m8085`, `-mvm1`, `-mgbz80`, and the Z80 family (see live `-h`) |
| **Standards** | The default is C23. The list is [80cc C23 notes](https://github.com/z88dk/z88dk/blob/master/doc/80cc_c23.md). Feature rows are on [80cc](Compiler---80cc). `__STDC_NO_VLA__`, `__STDC_NO_ATOMICS__`, `__STDC_NO_COMPLEX__` and `__STDC_NO_THREADS__` are 1. `--opt-disable` names are in [OPTIONS.md](https://github.com/z88dk/z88dk/blob/master/src/80cc/OPTIONS.md) |
| **Limits** | Under active development, miscomputes possible. |
| **Direct help** | `z88dk-80cc -h` |
| **Truth** | `src/80cc/`, `src/80cc/DESIGN_INDEX.md`, `support/benchmarks` |

## Multi (`-compiler=multi`)

| | |
|--|--|
| **Role** | Compile each C file with sccz80 and 80cc. Keep one body per function |
| **Select** | `-compiler=multi` on the `zcc` line |
| **Metric** | `--multi-compiler-metric=ticks` (default) or `size` |
| **Limits** | Classic small-C ABI only. An sdcc clib recipe is an error |
| **Truth** | [Tool — zcc](Tool---zcc). A short page is [Multi compiler](Compiler---multi) |

## Clang / LLVM (ez80-clang)

| | |
|--|--|
| **Role** | Experimental path through zcc (`-compiler=ez80clang` appears in `zcc -h`) |
| **Why** | Research and advanced experiments |
| **Limits** | Not the teaching default. Do not treat as production-equal to sccz80/zsdcc unless you prove the recipe on your machine |
| **Truth** | `zcc +<target> -h` Compiler section, [eZ80-Clang](Compiler-support#ez80-clang), install docs |

## How zcc selects the compiler

1. A **CLIB** recipe may set `-compiler=sdcc` (see `lib/config/*.cfg`).
2. You may override with **`-compiler=`**. The names zcc accepts are `sccz80`, `sdcc`, `80cc`, `multi`, `ez80clang`, `xcc`, `x80cc`, and `llvmz80`. Live help still prints `script` and omits the last three. `script` is rejected. The one-line list is on [Tool — zcc](Tool---zcc).
3. Newlib projects must use **one** compiler for the whole link. Classic projects can mix sccz80 and zsdcc objects more freely (see README).

## Classic vs newlib (one paragraph)

- **Classic** — default for most `+` targets. Headers under `include/`. Examples under `examples/`.
- **Newlib** — selected with `-clib=new`, `-clib=sdcc_ix`, or `-clib=sdcc_iy` where the target cfg defines them. Headers under `include/_DEVELOPMENT/common/`. Examples under `libsrc/_DEVELOPMENT/EXAMPLES`.

See [Headers: classic and newlib](Headers-Classic-vs-Newlib) and [Classic-Overview](Classic-Overview).

## Related

- [Getting started](Getting-Started)
- [Glossary](Glossary)
- [Tool — zcc](Tool---zcc)
- [sccz80 features](Compiler---sccz80)
- [80cc features](Compiler---80cc)
- [zsdcc features](Compiler---zsdcc)
- [Multi compiler](Compiler---multi)
- [Tool — sccz80](Tool---sccz80)
- [Tool — 80cc](Tool---80cc)
- [Tool — zsdcc](Tool---zsdcc)
- [eZ80-Clang](Compiler-support#ez80-clang)
