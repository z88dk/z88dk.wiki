<!-- draft:verified | prev:Tool---zcc.original.md -->

# Tool — zcc

`zcc` is the front end for compile, assemble, link, and optional appmake.

## Quick start

```text
zcc +cpm -vn hi.c -o hi
zcc +cpm -vn hi.c -o hi -create-app
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
zcc +zx -h
```

Always pass a **target** (`+name` or `-target=name`). Full learning path: [Getting started](Getting-Started).

## Capability summary

| Area | Behaviour |
|------|-----------|
| Inputs | `.c`, preprocessed C, `.asm` / `.s`, `.o`, `@list.lst` |
| Compilers | `-compiler=sccz80|sdcc|80cc|ez80clang` (see live help) |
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
| Float libraries | `--math32` (full IEEE main) / `--math16` (half **adjunct**; pair with a main lib for stdio); CPU-specific `.lib` via `ZCC_LIBCPU` |
| Quiet day-to-day | `-vn` |

Same compile line on both sides of an A/B library patch. Delete stale `.bin`/`.map` after installing a new library.

## Reference (from `zcc +zx -h`)

```text
zcc - Frontend for the z88dk Cross-C Compiler - v25141-6b30e0885e-20260716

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
      -compiler                 Set the compiler type from the command line (sccz80,sdcc,ez80clang,80cc)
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
      -SO                       Set the peephole optimiser setting for sdcc-peephole
      --fsigned-char            Use signed chars by default

Compiler (ez80-clang) options:
      -Cg                       Add an option to ez80-clang

Compiler (xcc) options:
      -Cx                       Add an option to ez80-clang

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

## Notes

1. **CPU flags** (`-m8085`, `-mz80n`, …) must match the libraries you link. Prefer the target cfg defaults unless you know you need an override.
2. **Math aliases** such as `--math32` and `--math16` expand to library and define flags. Confirm the matching `.lib` exists under `lib/clibs/`.
3. **Pragmas** write into `zcc_opt.def` for the CRT and libraries. See classic [Classic--Pragmas](Classic--Pragmas) and CRT docs.
4. Pass-through: `-Cc` sccz80, `-Cs` sdcc, `-Ca` assembler, `-Cl` linker, `-Cz` appmake, `-Cm` m4.

## Related

- [Getting started](Getting-Started)
- [Compilers](Compilers)
- [Tool — appmake](Tool---appmake)
- [Tool — z80asm](Tool---z80asm)
- [Configuration](Configuration)
