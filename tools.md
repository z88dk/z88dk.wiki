<!-- draft:verified | prev:tools.original.md -->

# Tools

Map of host tools. New users: stay on **zcc** until you need a specialised page. Experienced users: jump to the tool page for full options and **methodology**.

## Goal → tool

| Goal | Tools |
|------|--------|
| Compile / link / optional appmake | [zcc](Tool---zcc) |
| Cycle count of a timed region | [ticks](Tool---ticks) + map / `TIMER_*` |
| Where time goes (PC histogram) | ticks debugger + `hotspot on` → file `hotspots` |
| Function enter/leave profile | ticks `profiler` (needs debug symbols) |
| Confirm a symbol is linked | `.map` (`zcc -m`) + [z80nm](Tool---z80nm) |
| See codegen / synthetics | [dis](Tool-z88dk-dis), assembler `-l` listing |
| Peephole compiler output | [copt](Tool---copt) + `lib/z80rules.*` |
| A/B “did this patch matter?” | Same `zcc` line, [ticks](Tool---ticks), `cmp` binaries, map proof |
| Assemble / library | [z80asm](Tool---z80asm) (+ [CLI](Tool---z80asm---command-line), [directives](Tool---z80asm---directives), [input format](Tool---z80asm---input-format), [expressions](Tool---z80asm---expressions), [environment](Tool---z80asm---environment)) |
| Machine image | [appmake](Tool---appmake) (or `zcc -create-app`) → [Load and run](Load-and-Run) |
| Known-good recipes | [Examples](Examples) |
| Link / config failures | [Troubleshooting](Troubleshooting) |

## Always used

| Tool | Page | Role |
|------|------|------|
| zcc | [Tool — zcc](Tool---zcc) | Front end |
| z80asm | [Tool — z80asm](Tool---z80asm) | Assemble / link / librarian |
| appmake | [Tool — appmake](Tool---appmake) | Binary → tape/disk/ROM/hex |

## Compilers

| Tool | Page |
|------|------|
| sccz80 | [Tool — sccz80](Tool---sccz80), [Compilers](Compilers) |
| zsdcc | [Tool — zsdcc](Tool---zsdcc) |
| 80cc | [Tool — 80cc](Tool---80cc) |

## Measure and inspect

| Tool | Page | Help path |
|------|------|-----------|
| ticks | [Tool — ticks](Tool---ticks) | bare `z88dk-ticks` (not `-h`) |
| dis | [Tool — dis](Tool-z88dk-dis) | bare usage |
| z80nm | [Tool — z80nm](Tool---z80nm) | bare usage |
| zobjcopy | [Tool — zobjcopy](Tool---zobjcopy) | bare usage |
| gdb | [Tool — gdb](Tool-z88dk-gdb) | bare usage |
| copt | [Tool — copt](Tool---copt) | needs rules file; used by zcc |

## Libraries and data

| Tool | Page |
|------|------|
| z88dk-lib | [Tool — z88dk-lib](Tool---z88dk-lib) |
| zx0 | [Tool — zx0](Tool---zx0) |
| zx7 | [Tool — zx7](Tool---zx7) |

## Other

| Tool | Page |
|------|------|
| basck | [Tool — basck](Tool---basck) |
| asmpp | [Tool — asmpp](Tool---asmpp) |
| asmstyle | [Tool — asmstyle](Tool---asmstyle) |

## Internal (usually via zcc only)

- `z88dk-ucpp` — C preprocessor
- `z88dk-zpragma` — pragma processing
- `m4` — macro pass for `.asm.m4` / CRT

## Related

- [Getting started](Getting-Started)
- [Benchmarks](Benchmarks)
- [Home](Home)
