<!-- draft:verified | prev:Tool---z80asm.original.md -->

# Tool — z80asm (`z88dk-z80asm`)

**z80asm** is the z88dk relocatable macro assembler, linker, and librarian. It is not the same project as other tools named “z80asm” on the internet.

Normally you call it through **zcc**. Use the binary directly for pure asm projects, libraries, or debugging the link step.

## Quick start

```text
z88dk-z80asm file.asm
z88dk-z80asm -b file.o
z88dk-z80asm -xlibname.lib file1.o file2.o
z88dk-z80asm -h
```

Via zcc, assembler flags pass through **`-Ca`**.

## Capability summary

| Area | Support (this tree) |
|------|---------------------|
| CPUs | 8080/8085, gbz80, z80/z80n, z180, ez80 modes, Rabbit r2ka–r6k, r800, kc160 (see `-m` list) |
| Roles | assemble (`.asm`→`.o`), link (`-b`), library create (`-x`) / use (`-l`) |
| Sections | multi-section binaries; `-split-bin` |
| Floats in asm | `-float=` formats (genmath, ieee32, mbf*, …) |
| Synthetic opcodes | on by default; `-no-synth` disables |

## Subpages (detail)

| Page | Topic | Notes |
|------|--------|--------|
| [command line](Tool---z80asm---command-line) | CLI flags | Verified vs live `-h` (includes `-no-synth`, `-m4`, Rabbit 6k) |
| [directives](Tool---z80asm---directives) | ORG, SECTION, FLOAT, … | Includes module-local `@labels` |
| [preprocessor](Tool---z80asm---preprocessor) | `#define`, MACRO, ASSERT, IF | MACRO/`LOCAL`, REPT |
| [expressions](Tool---z80asm---expressions) | Expression syntax | |
| [environment](Tool---z80asm---environment) | Environment | thin |
| [input format](Tool---z80asm---input-format) | Source format | |
| [old manual](Tool---z80asm---old-manual) | Historical | |

When a subpage disagrees with **`z88dk-z80asm -h`** or `src/z80asm/`, the tool and source win.

## Changelog-backed features (verified)

From `src/z80asm/CHANGES.md`, `changelog.txt`, and smoke tests on this tree:

| Feature | Since (changelog) | Verify |
|---------|-------------------|--------|
| MACRO assembler | v2.2 | `src/z80asm` |
| Synthetic opcodes (default on) | v2.2 | `-no-synth` to disable; live `-h` |
| `FLOAT` directive / `-float=` formats | v2.2+ | live `-h` float list |
| 8085 undocumented ops; Z80N | v2.2 | `-m8085`, `-mz80n` |
| `#define` / `#undef` (no args) as `defc` alias | v2.5 / older CHANGES | smoke: `#define MYCONST 42` assembles |
| Local labels | v2.4 | CHANGES 2024-08-15 |
| CPU families ez80, r800, r4k–r6k, kc160 | v2.3–v2.4 | live `-m=` list |
| Fat libraries (`-m*`) | v2.3 | live `-h` |
| Process `file.asm.m4` via m4 | v2.4 | changelog |

Binary name is **`z88dk-z80asm`**. Help: `z88dk-z80asm -h`.


## Methodology (listings and libraries)

| Goal | Command pattern |
|------|-----------------|
| Expand synthetics / see opcodes | `z88dk-z80asm -m8085 -l file.asm` → read `.lis` |
| Build a library | `z88dk-z80asm -xlibname.lib file1.o file2.o` (or `@list`) |
| Incremental assemble | `-d` (only updated files) when used as in tree makefiles |
| Prove install | [z80nm](Tool---z80nm) on `lib/clibs/…` after copy |

Via zcc, pass assembler options with **`-Ca`**. Prefer matching **`-m`** CPU to the target CLIB.

After editing a shared object used by several CPU products (for example math32 `asm/z80/` sources), rebuild **every** library product that lists that file, then delete suite/bench `.bin`/`.map` before remeasure.

## Full help (live `z88dk-z80asm -h`)

```text
Z80 Macro Assembler 25141-6b30e0885e-20260716
(c) InterLogic 1993-2009, Paulo Custodio 2011-2026

Usage:
  z80asm [options] { @<modulefile> | <filename> }

  [] = optional, {} = may be repeated, | = OR clause.

  To assemble 'fred.asm' use 'fred' or 'fred.asm'

  <modulefile> contains list of file names of all modules to be linked,
  one module per line.

  File types recognized or created by z80asm:
    .asm   = source file
    .o     = object file
    .lis   = list file
    .bin   = Z80 binary file
    .sym   = symbols file
    .map   = map file
    .reloc = reloc file
    .def   = global address definition file

Help Options:
  -h                    Show help options
  -v                    Be verbose

Preprocessor Options:
  -IXIY                 Swap IX and IY registers
  -I[=]DIR              Add directory to include search path
  -D[=]SYMBOL[=VALUE]   Define a static symbol in decimal or hex
  -ucase                Convert identifiers to upper case
  -raw-strings          Double-quoted strings may include any character
                        except double quotes
  -m4[=]OPTIONS         Pass options to the m4 subprocess

Code Generation Options:
  -m[=]CPU              Assemble for the specified CPU, default z80, one of:
                        *, 8080, 8080_strict, 8085, 8085_strict, 
                        ez80, ez80_strict, ez80_z80, ez80_z80_strict, 
                        gbz80, gbz80_strict, 
                        kc160, kc160_strict, kc160_z80, kc160_z80_strict, 
                        r2ka, r2ka_strict, r3k, r3k_strict, r4k, r4k_strict, 
                        r5k, r5k_strict, r6k, r6k_strict, 
                        r800, r800_strict, 
                        z180, z180_strict, z80, z80_strict, z80n, z80n_strict
  -no-synth             Do not assemble synthetic opcodes
  -float[=]FORMAT       Set default float format, one of:
                        genmath, math48, ieee16, ieee32, ieee64,
                        z80, zx81, zx, z88, mbfs, mbf40, mbf64, am9511
  -opt-speed            Optimize for speed
  -debug                Add debug info to map file

Libraries:
  -L[=]DIR              Add directory to library search path
  -x[=]FILE[.lib]       Create a library file.lib
  -l[=]FILE[.lib]       Use library file.lib

Binary Output:
  -O[=]DIR              Output directory
  -o[=]FILE             Output binary file
  -b                    Assemble and link/relocate to file.bin
  -split-bin            Create one binary file per section
  -d                    Assemble only updated files
  -R                    Create relocatable code
  -reloc-info           Generate binary file relocation information
  -r[=]ADDR             Relocate binary file to given address in decimal or hex
  -f[=]BYTE             Default value to fill in DEFS in decimal or hex

Output File Options:
  -s                    Create symbol table file.sym
  -l                    Create listing file.lis
  -m                    Create address map file.map
  -g                    Create global definition file.def

Appmake Options:
  +zx81                 Generate ZX81 .P file, origin at 16514
  +zx                   Generate ZX Spectrum .tap file, origin defaults to
                        23760 (in a REM), but can be set with -rORG >= 24000
                        for above RAMTOP
```

## Related

- [Tool — zcc](Tool---zcc)
- [Tool — z80nm](Tool---z80nm)
- [Tool — zobjcopy](Tool---zobjcopy)
- Source: `src/z80asm/`
