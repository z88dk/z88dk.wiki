# Multi compiler

`-compiler=multi` compiles each C file with sccz80 and with 80cc. The helper `z88dk-zcc-multi` then keeps one body per function. `z88dk-z80asm` assembles that one file.

Choose it from [Which C compiler?](Compilers). The switches and the variant rules are on [Tool — zcc](Tool---zcc).

## What you pass

The last `-compiler=` on the command line wins. Do not pass `-fframe-pointer` or `-fomit-frame-pointer`. Multi selects those flags per variant.

| Switch | Default | Meaning |
|--------|---------|---------|
| `-compiler=multi` | off | Enable multi mode |
| `--multi-compiler-metric=ticks` | ticks | Keep the lower static T-state sum |
| `--multi-compiler-metric=size` | | Keep the smaller assembled body |
| `--multi-compiler-report=path` | unset | Write a TSV of winners and scores |

The ticks metric is a static sum from the assembly text. It does not run the program.

## Variants

1. `sccz80` uses stack locals.
2. `80cc-sp` is 80cc with `-fomit-frame-pointer`. It is always built.
3. `80cc-fp` is 80cc with `-fframe-pointer`. It is built only when 80cc treats the CPU as having `IX`.

An 8080, 8085, vm1, or gbz80 build has two variants. A Z80-family build has three.

## Limits

Multi is the classic small-C ABI. `-compiler=multi` with an sdcc clib is an error. The message is `-compiler=multi does not support the sdcc ABI`.

Named file-scope data comes from sccz80 only. A file that changes a global layout under `#ifdef __80CC` is invalid for multi.

[z80-bench](https://zlfn.github.io/z80-bench/) does not score `-compiler=multi`. Feature rows for the two compilers are on [sccz80](Compiler---sccz80) and [80cc](Compiler---80cc).
