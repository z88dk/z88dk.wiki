<!-- draft:verified | prev:Home.original.md -->

![](https://raw.githubusercontent.com/wiki/z88dk/z88dk/images/logo.gif)

# z88dk

z88dk is a development kit for the **8080**, **8085**, **KR580VM1 (vm1)**, **gbz80**, **z80**, **z180**, **z80n**, **kc160**, and **Rabbit** processors.

It includes C compilers, an assembler / linker / librarian, compression tools, and **appmake** to turn raw binaries into tapes, disks, ROMs, and hex files.

You can write pure C, pure assembly, or any mix. C and asm call each other and share the hand-written libraries.

## New user path

1. [Install](installation) — set `PATH` and `ZCCCFG`
2. [Getting started](Getting-Started) — first `zcc` command
3. [Examples](Examples) — verified recipes from the tree
4. [Glossary](Glossary) — target, CLIB, classic, newlib, appmake, …
5. [Which C compiler?](Compilers) — sccz80, zsdcc, 80cc, clang path
6. [Classic overview](Classic-Overview) **or** [Newlib overview](Newlib-Overview) (pick one library world)
7. [Headers: classic and newlib](Headers-Classic-vs-Newlib)
8. Your [platform](Platform) page (common machines listed at the top)
9. [Load and run](Load-and-Run) — after `-create-app`, what file to load
10. [Tools map](tools) when you need a flag or utility

## I want to…

| Task | Start here |
|------|------------|
| Copy a known-good build line | [Examples](Examples) |
| Fix a link or config error | [Troubleshooting](Troubleshooting) |
| Program file I/O / FatFs | [Disk and files](Disk-and-Files) |
| Understand `.tap` / `.com` / `.nex` / `.ihx` | [Load and run](Load-and-Run) |
| Measure cycles | [Tool — ticks](Tool---ticks) |

## Experienced user entry points

| Need | Page |
|------|------|
| Full `zcc` options | [Tool — zcc](Tool---zcc) |
| Assembler / linker | [Tool — z80asm](Tool---z80asm) |
| Tape / disk / ROM / hex | [Tool — appmake](Tool---appmake), [Load and run](Load-and-Run) |
| Cycle timing / CPU emu | [Tool — ticks](Tool---ticks) |
| Classic libraries | [Classic-Overview](Classic-Overview) |
| Newlib / FatFs | [Newlib overview](Newlib-Overview), [Disk and files](Disk-and-Files), [File I/O and FatFs](Newlib_File_IO_and_FatFs) |
| Maths | [Classic Maths Libraries](Classic--Maths-Libraries), [math32](Math32), [math16](Math16) |
| KR580VM1 | [KR580VM1](kr580vm1) |
| Benchmarks | [Benchmarks](Benchmarks) |
| Platform list | [Platform](Platform) |
| Link / build failures | [Troubleshooting](Troubleshooting) |

## Libraries (two worlds)

z88dk has two library worlds. Much of the standard C surface is shared, but headers, CRTs, and targets still differ. Do not mix them casually.

### Classic

- Default for most `+` targets
- Over [100 platforms](Platform)
- Headers: `include/`
- Start: [Classic-Overview](Classic-Overview)
- Examples: `examples/`

### Newlib

- Selected with `-clib=new`, `-clib=sdcc_ix`, or `-clib=sdcc_iy` where the target cfg defines them
- Targets with newlib recipes in this tree include: `+cpm`, `+hbios`, `+rc2014`, `+scz180`, `+sms`, `+yaz180`, `+z80`, `+z180`, `+zx`, `+zxn`, `+embedded`
- Headers: `include/_DEVELOPMENT/common/`
- Start: [Newlib overview](Newlib-Overview)
- Longer newlib intro only: [Introduction (newlib)](Introduction) — **not** an intro to classic z88dk
- Examples: `libsrc/_DEVELOPMENT/EXAMPLES`

### File I/O (newlib / CP/M)

- Host CP/M filesystem: unprefixed `open` / `read` / `write` (BDOS FCB) on suitable subtypes
- FatFs (`f_*`): optional block-device stack via [z88dk-lib](Tool---z88dk-lib)
- Detail: [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs)

## Compilers (summary)

| Compiler | Typical select | Role |
|----------|----------------|------|
| **sccz80** | default / `-clib=new` | Native default; broad CPUs |
| **zsdcc** | `-clib=sdcc_iy` or `sdcc_ix` | Optimising C on Z80-class |
| **80cc** | `-compiler=80cc` | Alternate small-C; A/B and some benches |
| **ez80clang** | `-compiler=ez80clang` | Experimental |

Full decision table: [Compilers](Compilers).

## Tools (summary)

| Tool | Role |
|------|------|
| [zcc](Tool---zcc) | Front end: compile, assemble, link, optional appmake |
| [z80asm](Tool---z80asm) | Assembler / linker / librarian |
| [appmake](Tool---appmake) | Binary → machine image (`-create-app` or direct) |
| [ticks](Tool---ticks) | Emulator, cycle counts, debugger |
| [z80nm](Tool---z80nm) | Library / object listing |
| [dis](Tool-z88dk-dis) | Multi-CPU disassembler |
| [gdb](Tool-z88dk-gdb) | GDB client for ticks / gdbserver |
| [zobjcopy](Tool---zobjcopy) | Object and library edit |
| [z88dk-lib](Tool---z88dk-lib) | Third-party library install |
| [copt](Tool---copt) | Peephole on **compiler** output |
| zx0 / zx7 | Host-side compression |

Full map: [tools](tools).

## Benchmarks

Numbers and recipes live under `support/benchmarks` and on [Benchmarks](Benchmarks). Prefer numbers over marketing claims.

## External guides

- [RC2014 — Using Z88DK](https://github.com/RC2014Z80/RC2014/wiki/Using-Z88DK) (also draft copy under `external/RC2014-Using-Z88DK.md`)

## Related

- [installation](installation)
- [Glossary](Glossary)
- [Getting started](Getting-Started)
- [Configuration](Configuration) (newlib library build options — advanced)
- [license](license)

---

## Previous wiki version

This wiki was restructured in 2026. For the **pre-rewrite** text of this page and other pages, use the page history (revisions from before the rewrite):

- **[Home page history](https://github.com/z88dk/z88dk/wiki/Home/_history)** — open any revision from before the dual-audience rewrite (for example commits up to and including `286344e`, *Updated Classic Maths Libraries*)
- On any other wiki page: use the **History** link in the page header for that page’s earlier text
