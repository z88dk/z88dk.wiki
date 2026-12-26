# Compiler support

> **Experimental.** z88dk supports using a number of 3rd party compilers for code generation. A lot of the compatibility is derived from rewriting the output assembly which can be fragile if the output changes.

## CPU support

One factor in choosing which compiler to use, is what CPU is being targeted. Unfortunately not all compilers support all the CPUs supported by z88dk.

| CPU | sccz80 | 80cc | sdcc | ez80-clang | xcc | x80cc | llvmz80 |
|-|-|-|-|-|-|-|-|
| 8080 | :white_check_mark: | :white_check_mark: | :x:| :x: | :x: | :white_check_mark: | :x: |
| 8085 | :white_check_mark: | :white_check_mark: | :x: | :x: | :x: | :white_check_mark: | :x: |
| gbz80 | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :x: | :x: | :x: |
| z80 | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| z80n | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:(1) | :white_check_mark:(1) | :white_check_mark:(1) | :white_check_mark:(1) |
| z180 | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |  :x: | :x: | :x: |
| ez80_z80 | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:(2) |  :x: | :x: | :x: |
| r2ka | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :x: | :x: | :x: |
| r3k | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :x: | :x: | :x: |
| r4k | :white_check_mark:(3) |:white_check_mark: | :white_check_mark:(3) | :x: | :x: | :x: | :x: |
| kc160 | :white_check_mark:(4) | :white_check_mark: | :white_check_mark:(4) | :white_check_mark:(4) | :white_check_mark:(4) | :white_check_mark:(4) | :white_check_mark:(4) |

(1) Compiles to z80 code only and doesn't take benefit of added instructions

(2) Only takes limited benefit of added instructions

(3) Generates r2ka/r3ka compatible code and assembles for r4k

(4) Generates z80 code and assembles for kc160

Decision table for all compilers: [Compilers](Compilers).

## Specifying which compiler to use

With the classic library, the switch is `-compiler=` and one of `sccz80`, `sdcc`, `80cc`, `multi`, `ez80clang`, `xcc`, `x80cc`, or `llvmz80`. One line on each name is on [Tool — zcc](Tool---zcc). Feature pages: [sccz80](Compiler---sccz80), [80cc](Compiler---80cc), [zsdcc](Compiler---zsdcc), [multi](Compiler---multi).

## sccz80

sccz80 is the default compiler for classic compilations. It's a much updated version of the original Small C compilea. The language surface and the z80-bench rows are on [sccz80](Compiler---sccz80). Falling off the end of `int main` returns 0. `__STDC_VERSION__` stays `199901L`. The notes are [80cc C23 notes](https://github.com/z88dk/z88dk/blob/master/doc/80cc_c23.md).

## sdcc/zsdcc (`-compiler=sdcc`)

zsdcc is z88dk's patched version of the sdcc compiler.

## 80cc (`-compiler=80cc`)

80cc is a new optimising compiler being built in-house supporting modern C. The overall aim is to compile as quickly as sccz80, with the generated code running as quickly as sdcc, whilst supporting all of z88dk's target CPUs.

### Known missing features

* VLAs
* _BitInt
* Explicit _Float32, _Float64
* _Atomic
* _Complex

### Code generation characteristics

80cc supports both framepointer and sp relative based compilation. Where the CPU has IX, the default is a frame pointer. The compiler can render a function against the stack pointer when that result is smaller or faster. Compile time is very quick, generated code is considerably faster than sccz80 and performance is broadly on a par and
frequently faster than sdcc. As a downside, sometimes the generated code may be larger. The language list is [80cc C23 notes](https://github.com/z88dk/z88dk/blob/master/doc/80cc_c23.md). The default standard is C23.

### Supported calling conventions

80cc supports the same calling conventions as sccz80 - it defaults to `__smallc` for compatibility with the classic library.


## xcc (`-compiler=xcc`)

xcc is a new (2026) C23 compiler for the z80 only. More details on lanaguage support can be found here: https://github.com/retro-vault/xyz/blob/main/x/src/xcc/README.md

## llvm-z80 (`-compiler=llvmz80`)

At present only the older ravn fork is supported.

## x80cc (`-compiler=x80cc`)

x80cc is a closed source 8080 only compiler with a licence and country of origin that means that legal guidance should be sought before relying on it.

## eZ80-Clang

### Downloading and installing ez80-clang

**Note, ez80-clang frequently generates broken binaries - use for codegen probes only**

The z88dk project doesn't make any modifications to clang, so you download CEDev-toolchain from https://github.com/CE-Programming/toolchain/releases and copy CEDev/bin/ez80-clang[.exe] into z88dk/bin.

Note on windows, CEDev releases newer than 11.2 do not appear to work on Windows. The new MacOS builds however to work.

Builds based on llvm 19.0 seem to generate broken code.

### Code generation characteristics 

The code generated by `ez80-clang` makes extensive use of both index registers (and index halves) and as such is not suitable for generating code that is intended to run on targets that reserve either of the index registers. For example the generated code would probably cause a ZX81 to crash very quickly. 

Code generation using clang is very quick and the generated code sometimes bears little relation to the input - for example loops may be aggressively optimised away. This can result in larger code than that generated by the other two compilers.

The code generated for operations involving 32 bit integer values is not particularly optimal in either size or speed. For example the classic md5 algorithm used as part of the autotests is both significantly larger and over twice as slow as the other compilers.

On the other hand, running the enigma example (which uses int8 and int16 types) generates code of comparable size and executes in about 50% of the time of the other compilers.

### Calling convention

Clang broadly uses the `__stdc` [calling convention](CallingConventions) with a small modification to the 8 bit return register:

Parameter size (bytes) | Stack size  (bytes) | Return registers |
|-|-|-|
| 1 | 2 | `a` |
| 2 | 2 | `hl` |
| 4 | 4 | `dehl` |
| 8 | 8 | `iybcdehl` |

The `__smallc`, `__z88dk_callee`, `__z88dk_fastcall` or any other calling conventions provided by z88dk are not supported.

This calling convention has, somewhat surprisingly, proven to more compatible with the classic library (where for historical reasons 8 bit return values and parameters have been avoided) than newlib. Compatibility with classic is achieved by using a macro (`__ZPROTOx`) that creates an inline function prototype with the parameters reversed. This does not create any additional overhead, except when the address of the function is taken as a function pointer.

### Library support

Not all of classic has been exported to all 3rd party compilers. However most applications just using the C standard library should work. If you need a function, check the header files, if takes multiple arguments it will be defined using `__ZPROTOx` when it's been exported to clang. Should something you need not be available raise in the forum or here with an Issue.

