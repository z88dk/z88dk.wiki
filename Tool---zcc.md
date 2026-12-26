# Tool — zcc

`zcc` is the front end for compile, assemble, link, and optional appmake.

## Quick start

```text
zcc +cpm -vn hi.c -o hi
zcc +cpm -vn hi.c -o hi -create-app
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
zcc +cpm -compiler=multi -vn hi.c -o hi
zcc +zx -h
```

Always pass a **target** (`+name` or `-target=name`). Full learning path: [Getting started](Getting-Started).

## Capability summary

| Area | Behaviour |
|------|-----------|
| Inputs | `.c`, preprocessed C, `.asm` / `.s`, `.o`, `@list.lst` |
| Compilers | `-compiler=` is `sccz80` (default), `sdcc`, `80cc`, `multi`, `ez80clang`, `xcc`, `x80cc`, or `llvmz80` |
| Libraries | `-clib=` recipes from `lib/config/<target>.cfg` |
| Output | linker binary; `-create-app` runs appmake |
| Verbose | `-v` shows every tool command; `-vn` quiet |

`-clib` and `-subtype` lists in help are **target-specific**. The dump below was taken with `zcc +zx -h` on this tree. Run the same command for your target.

## Methodology notes

| Need | zcc usage |
|------|-----------|
| Map for ticks / hotspots | Add **`-m`** (or `-gen-map-file`); pass the `.map` to ticks with `-x` |
| See every tool step | **`-v`** (not `-vn`) |
| Bound performance work | Classic `+test` + `-DTIMER` labels; see [ticks](Tool---ticks) |
| Mix sccz80 and 80cc per function | **`-compiler=multi`**. Default metric is static ticks |
| Float libraries | `--math32` (full IEEE main) / `--math16` (half **adjunct**; pair with a main lib for stdio); CPU-specific `.lib` via `ZCC_LIBCPU` |
| Quiet day-to-day | `-vn` |

Same compile line on both sides of an A/B library patch. Delete stale `.bin`/`.map` after installing a new library.

## Compiler names

`zcc +test -h` prints `(sccz80,sdcc,ez80clang,80cc,multi,script)` on the `-compiler` line. That text omits `xcc`, `x80cc`, and `llvmz80`. The name `script` is rejected. The names below are the ones zcc accepts.

| Name | What it runs |
|------|----------------|
| `sccz80` | Default. One pass, and no intermediate representation. Program `z88dk-sccz80`. |
| `sdcc` | z88dk's patched SDCC. Program `z88dk-zsdcc`. |
| `80cc` | In-house compiler. The default language is C23. Program `z88dk-80cc`. |
| `multi` | sccz80 and 80cc, then one body per function. See the next section. |
| `ez80clang` | Unmodified `ez80-clang`. Only this name accepts C++. |
| `xcc` | External program `xcc`. zcc treats it as C11 only. |
| `x80cc` | External program `x80cc`. zcc stops the language at C23. |
| `llvmz80` | llvm-z80 clang. Program `llvmz80-clang`. |

Feature pages: [sccz80](Compiler---sccz80), [80cc](Compiler---80cc), [zsdcc](Compiler---zsdcc), [multi](Compiler---multi).

## Multi compiler (`-compiler=multi`)

`-compiler=multi` compiles each C translation unit with sccz80 and 80cc. The helper `z88dk-zcc-multi` then selects one body per function. It writes one assembly file. `z88dk-z80asm` then follows the existing assemble and link path.

The last `-compiler=` on the command line wins.

The variant set follows 80cc CPU capability. There is no private CPU list.

1. `sccz80` — stack locals.
2. `80cc-sp` — 80cc with `-fomit-frame-pointer`. Always.
3. `80cc-fp` — 80cc with `-fframe-pointer`. Only when 80cc treats the CPU as having IX.

No-IX CPUs (8080, 8085, vm1, gbz80) get two variants. Z80-family CPUs get three.

Each variant has its own preprocess. Files that use `#ifdef __80CC` keep that path.

| Switch | Default | Meaning |
|--------|---------|---------|
| `-compiler=multi` | off | Enable multi mode |
| `--multi-compiler-metric=ticks` | ticks | Pick the lower static T-state sum |
| `--multi-compiler-metric=size` | | Pick the smaller assembled body |
| `--multi-compiler-report=path` | unset | Write a TSV of winners and scores |

Unknown metric values are an error.

Multi applies to `.c` inputs (and `.i` after preprocess). `.asm`, `.s`, `.o`, and `.m4` pass through unchanged.

An sdcc clib recipe with `-compiler=multi` is an error. Multi is the classic small-C ABI only. The message is `-compiler=multi does not support the sdcc ABI`. zsdcc is not invoked.

Do not pass `-fframe-pointer`, `-fomit-frame-pointer`, or the same flags via `-Cc`. Multi selects those flags per variant.

Any variant compile or copt error fails the file. There is no silent fallback to one compiler.

Named file-scope data comes from sccz80 only. If `#ifdef __80CC` changes a global layout, the file is invalid for multi.

With `-v`, zcc prints one winner line per function and a `zcc-multi-summary:` block. `-vn` is quiet.

`--multi-compiler-report` on a `@lst` job overwrites the TSV once per `.c` file. The file that remains is the last translation unit. Use `-v` summaries for a multi-file job. Pass a distinct report path per file if you need one TSV per unit.

The ticks metric is a static T-state sum from the assembly source. It is not TIMER. It does not run the program in `z88dk-ticks`. Size is listing opcode bytes after the function label. `jp (hl)`, `halt`, or an unknown opcode makes that body unusable for ticks. If any present variant is unusable, the pick is size among all bodies.

80cc-fp must not call a selected sccz80 or 80cc-sp body in the same file. 80cc-fp keeps a live IX frame. sccz80 and 80cc-sp may clobber IX. The selector picks the cheaper legal fix.

Full rules: [zcc-compiler-multi.md](https://github.com/z88dk/z88dk/blob/master/src/zcc-multi/zcc-compiler-multi.md) in the tree.

Example:

```text
zcc +test -compiler=multi --multi-compiler-metric=ticks -v \
  -DSTATIC -DTIMER -D__Z88DK -O2 --opt-code-speed \
  fannkuch.c -o fannkuch.bin -lndos -m
```

Shape of `-v` lines:

```text
zcc-multi: _foo selected=80cc-fp sccz80=42/130 80cc-sp=40/125 80cc-fp=38/120
zcc-multi-summary: selected sccz80=0 80cc-sp=0 80cc-fp=1
zcc-multi-summary: ticks selected=120 sccz80=130 saved_vs_sccz80=10
```

Numbers are `bytes/static-ticks`. Missing variant columns show `-`.


## Reference (from `zcc +zx -h`)

```text
zcc - Frontend for the z88dk Cross-C Compiler - v28020-3dd68e40c4-20261223

Usage: zcc +[target] {options} {files}
   -v -verbose                  Output all commands that are run (-vn suppresses)
   -h -help                     Display this text
      -o                        Set the basename for linker output files
      -specs                    Print out compiler specs

CPU Targetting:
      -m8080                    Generate output for the i8080
      -m8085                    Generate output for the i8085
      -mz80                     Generate output for the z80
      -mz80_ixiy                Generate output for the z80 with ix/iy swap
      -mz80_strict              Generate output for the documented z80
      -mz80n                    Generate output for the z80n
      -mz180                    Generate output for the z180
      -mr2ka                    Generate output for the Rabbit 2000
      -mr3k                     Generate output for the Rabbit 3000
      -mr4k                     Generate output for the Rabbit 4000
      -mr6k                     Generate output for the Rabbit 6000
      -mgbz80                   Generate output for the gbz80
      -mez80_z80                Generate output for the ez80 (z80 mode)
      -mkc160                   Generate output for the KC160 (z80 mode)
      -mr800                    Generate output for the R800 (z80-linkable object)
      -mvm1                     Generate output for the KR580VM1

Target options:
      -target                   Set the target (alternative to + syntax)
      -subtype                  Set the target subtype
      -clib                     Set the target clib type
      -crt0                     Override the crt0 assembler file to use
      -startuplib               Override STARTUPLIB - compiler base support routines
      --no-crt                  Link without crt0 file (if possible, may not be successful)
      -startup                  Set the startup type
      -zorg                     Set the origin (only certain targets)
      -nostdlib                 If set ignore INCPATH, STARTUPLIB
      -pragma-redirect          Redirect a function
      -pragma-define            Define the option in zcc_opt.def
      -pragma-output            Define the option in zcc_opt.def (same as above)
      -pragma-export            Define the option in zcc_opt.def and export as public
      -pragma-need              NEED the option in zcc_opt.def
      -pragma-bytes             Dump a sequence of bytes zcc_opt.def
      -pragma-string            Dump a string zcc_opt.def
      -pragma-include           Process include file containing pragmas

Lifecycle options:
      -m4                       Stop after processing m4 files
   -E --preprocess-only         Stop after preprocessing files
      -dD                       Print macro definitions in -E mode in addition to normal output
   -c --compile-only            Stop after compiling .c .s .asm files to .o files
   -a --assemble-only           Stop after compiling .c .s files to .asm files
   -S --assemble-only           Stop after compiling .c .s files to .asm files
   -x                           Make a library out of source files
      -xc                       Explicitly specify file type as C
      -create-app               Run appmake on the resulting binary to create emulator usable file

M4 options:
      -Cm                       Add an option to m4
      -copy-back-after-m4       Copy files back after processing with m4

Preprocessor options:
      -M                        Emit Makefile dependencies (implies no further processing)
      -MM                       Emit Makefile dependencies, including system headers (implies no further processing)
      -MF                       Emit Makefile dependencies, including system headers (implies -E)
      -MD                       Generate a .d file with dependencies, including system headers
      -MMD                      Generate a .d file with dependencies
      -MT                       Specify the dependency target
      -Cp                       Add an option to the preprocessor
      -D                        Define a preprocessor option
      -U                        Undefine a preprocessor option
      -I                        Add an include directory for the preprocessor
      -iquote                   Add a quoted include path for the preprocessor
      -isystem                  Add a system include path for the preprocessor

Compiler (all) options:
      -std                      Set the C standard: c99, c11, c17, c23, c2y (and the gnu forms). sccz80 stays at C99
      -compiler                 Set the compiler type from the command line (sccz80,sdcc,ez80clang,80cc,multi,script)
      --multi-compiler-metric   Metric for -compiler=multi: ticks (default) or size
      --multi-compiler-report   Write a TSV winner report for -compiler=multi
      --c-code-in-asm           Add C code to .asm files
      --no-nop-comment          Disable nop-comment inlined asm in sdcc output
      --opt-code-speed          Optimize for code speed
      -debug                    Enable debugging support
      --allseg                  Redirect all compiler output to the same segment
      --codeseg                 Redirect compiler code segment
      --constseg                Redirect compiler const segment
      --dataseg                 Redirect compiler data segment
      --bssseg                  Redirect compiler bss segment

Compiler (sccz80) options:
      -Cc                       Add an option to sccz80
      -set-r2l-by-default       (sccz80) Use r2l calling convention by default
      -O                        Set the peephole optimiser setting for copt
      -Ch                       Add an option to the sccz80 peepholer

Compiler (sdcc) options:
      -Cs                       Add an option to sdcc
      --opt-code-size           Optimize for code size (sdcc only)
      --opt-jr-uncond           Relax unconditional jp to jr (80cc only; smaller, slower on z80)
      -SO                       Set the peephole optimiser setting for sdcc-peephole
      --fsigned-char            Use signed chars by default

Compiler (ez80-clang) options:
      -Cg                       Add an option to ez80-clang

Compiler (xcc) options:
      -Cx                       Add an option to xcc

Assembler options:
      -Ca                       Add an option to the assembler
      -z80-verb                 Make the assembler more verbose

Linker options:
      -Cl                       Add an option to the linker
      -L                        Add a library search path
      -l                        Add a library
      -bn                       Set the output file for the linker stage
      -reloc-info               Generate binary file relocation information
   -m -gen-map-file             Generate an output map of the final executable
   -s -gen-symbol-file          Generate a symbol map of the final executable
      --list                    Generate list files

Appmake options:
      -Cz                       Add an option to appmake

Misc options:
      -g                        Generate a global defc file of the final executable (-g -gp -gpf:filename)
      -alias                    Define a command line alias
      --lstcwd                  Paths in .lst files are relative to the current working dir
      -custom-copt-rules        Custom user copt rules
      -no-cleanup               Don't cleanup temporary files

Argument Aliases:

--conio-selector     -pragma-redirect:fputc_cons=fputc_cons_selector 
--generic-console    -pragma-redirect:fputc_cons=fputc_cons_generic -D__HAVE_GENCON -pragma-define:__HAVE_GENCON=1
--hardware-keyboard  -pragma-redirect:fgetc_cons=fgetc_cons_inkey -pragma-redirect:getk=getk_inkey 
--vt100              -pragma-need=ansiterminal -D__CONIO_VT100 
--math-mbf32         -Cc-fp-mode=mbf32   -lmbf32@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_MBF32 -Ca-D__MATH_MBF32 -D__MATH_MBF32
--math-mbf64         -Cc-fp-mode=mbf64   -pragma-define:CLIB_64BIT_FLOATS=1   -lmbf64
--math-bbc           -Cc-fp-mode=z88     -lbbc_math@{ZCC_LIBCPU}
--math-dai32         -Cc-fp-mode=am9511  -ldaimath32@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_DAI32 -Ca-D__MATH_DAI32 -D__MATH_DAI32
--math-am9511        -Cc-fp-mode=ieee    -lam9511@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_AM9511 -Ca-D__MATH_AM9511 -D__MATH_AM9511
--math-cpc           -Cc-fp-exponent-bias=128 -Cc-fp-mantissa-size=5     -lcpcz80_math -D__MATH_CPC
--fastmath           -lfastmath@{ZCC_LIBCPU}
--genmath            -Cc-fp-mode=z80 -lgenmath@{ZCC_LIBCPU}
--math48             -Cc-fp-mode=z80 -lmath48@{ZCC_LIBCPU} -Cc-D__MATH_MATH48 -Ca-D__MATH_MATH48 -D__MATH_MATH48
--mbf32              -Cc-fp-mode=mbf32   -lmbf32@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_MBF32 -Ca-D__MATH_MBF32 -D__MATH_MBF32
--mbf64              -Cc-fp-mode=mbf64   -pragma-define:CLIB_64BIT_FLOATS=1   -lmbf64
--daimath            -Cc-fp-mode=am9511  -ldaimath32@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_DAI32 -Ca-D__MATH_DAI32 -D__MATH_DAI32
--math16             -lmath16@{ZCC_LIBCPU} --opt-code-speed=inlineints -Cc-D__MATH_MATH16 -Ca-D__MATH_MATH16 -D__MATH_MATH16
--math32             -Cc-fp-mode=ieee    -lmath32@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_MATH32 -Ca-D__MATH_MATH32 -D__MATH_MATH32
--am9511             -Cc-fp-mode=ieee    -lam9511@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_AM9511 -Ca-D__MATH_AM9511 -D__MATH_AM9511
--am9511h            -Cc-fp-mode=ieee    -lam9511h@{ZCC_LIBCPU} -pragma-define:CLIB_32BIT_FLOATS=1 -Cc-D__MATH_AM9511 -Ca-D__MATH_AM9511 -D__MATH_AM9511

-clib options:

-clib=default       
-clib=noclib        
-clib=ansi          
-clib=new           
-clib=sdcc_ix       
-clib=sdcc_iy       

-subtype options:

-subtype=none       
-subtype=default    
-subtype=wav        
-subtype=turbo      
-subtype=rom        
-subtype=zxvgs      
-subtype=if2        
-subtype=sna        
-subtype=dot        
-subtype=dotx       
-subtype=bin        
-subtype=plus3      

Options:

```

## Float libraries

```text
-lm            From v2.5: math32 (same as --math32). Before v2.5: classic
               genmath, newlib math48.
--math32       IEEE binary32. Same as v2.5 -lm.
--genmath      6-byte genmath. sccz80 or 80cc. On +zx81 / +lambda the
               library is genmath_zx81.
--math48       6-byte math48. sccz80 or 80cc (zsdcc stores 4-byte IEEE).
               Newlib Z180 links m_z180.
--mbf64        8-byte Microsoft. sccz80 or 80cc (-fp-mode=mbf64).
--math-mbf32   Microsoft 32-bit, including the machines whose ROM
               stubs are built into that library. Not the v2.5 default.
-lmz           ROM maths (unchanged). See the table below.
```

Excepted targets: `+zx81` and `+lambda` `-lm` is `genmath_zx81` (the ROM interrupt does not save AF'). `showlib3d` (`+zx`, `+msx`, `+vz`, `+px8`) and `sndtest` (`+zx`, `+vz`) stay on `--genmath`.

ROM maths (`-lmz`):

| Target | Library |
|---|---|
| `+zx`, and classic `+zxn` | `mzx` |
| `+ts2068` | `m2068` |
| `+cpc` | `cpc_math` |
| `+z88` | `z88_math` |
| `+zx81` | `m81` |
| `+lambda` | `mlambda_tiny` |

## Notes

1. **CPU flags** (`-m8085`, `-mz80n`, …) must match the libraries you link. Prefer the target cfg defaults unless you know you need an override.
2. **Math aliases** such as `--math32` and `--math16` expand to library and define flags. Confirm the matching `.lib` exists under `lib/clibs/`.
3. **Pragmas** write into `zcc_opt.def` for the CRT and libraries. See classic [Classic--Pragmas](Classic--Pragmas) and CRT docs.
4. Pass-through: `-Cc` sccz80, `-Cs` sdcc, `-Ca` assembler, `-Cl` linker, `-Cz` appmake, `-Cm` m4.
5. **`-compiler=multi`** is classic small-C only. An sdcc clib recipe is an error. Do not pass frame-pointer flags. The ticks metric does not run the program.
6. Parallel bare `zcc` in one working directory can corrupt shared `zcc_opt.def`. Run sequential jobs, or use separate directories.

## Related

- [Getting started](Getting-Started)
- [Compilers](Compilers)
- [Tool — appmake](Tool---appmake)
- [Tool — z80asm](Tool---z80asm)
- [Tool — ticks](Tool---ticks)
- [Configuration](Configuration)
- [zcc multi-compiler specification](https://github.com/z88dk/z88dk/blob/master/src/zcc-multi/zcc-compiler-multi.md)
