<!--
  wiki-draft-status: verified
  audience: experienced
  phase: A
  verified-date: 2026-07-30
  truth: README.md tool list; live binaries
-->


> **Preservation:** The previous live-wiki text for this page is kept in [tools.original.md](tools.original.md) and in `_archive/`. Nothing from the old page was deleted.
# Tools

Map of host tools. New users: stay on **zcc** until you need a specialised page. Experienced users: jump to the tool page for full options.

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
- [Home](Home)
