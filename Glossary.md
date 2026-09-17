<!-- draft:verified -->

# Glossary

Short definitions for words used on the new-user path. Full detail lives on the linked pages.

| Term | Meaning |
|------|---------|
| **target** | Machine or OS recipe selected as `zcc +name`. Loads `lib/config/<name>.cfg`. |
| **CLIB** | Library / compiler recipe name on the `zcc` line (`-clib=…`). Also a line type inside each target cfg. |
| **classic** | Default library world for most targets. Headers under `include/`. Examples under `examples/`. See [Classic-Overview](Classic-Overview). |
| **newlib** | Second library world. Select with `-clib=new`, `sdcc_ix`, or `sdcc_iy` where the cfg allows. Headers under `include/_DEVELOPMENT/common/`. See [Newlib-Overview](Newlib-Overview). |
| **CRT / crt0** | Startup code and memory map for the program. Classic: often `CRT0` in the cfg. Newlib: often an m4 CRT path on the CLIB line. |
| **subtype** | Packaging or hardware variant (`-subtype=…`). Examples: tape vs disk, DOT command, serial board. Listed in the target cfg and `zcc +target -h`. |
| **sccz80** | Native z88dk C compiler. Default for most classic recipes and for newlib `-clib=new`. See [Compilers](Compilers). |
| **zsdcc** | Patched SDCC in the z88dk tree. Selected with `-clib=sdcc_iy` or `sdcc_ix` (or `-compiler=sdcc` on classic). Z80-class optimising path. |
| **80cc** | Alternate small-C front end (`-compiler=80cc`). Used for A/B checks and some benches. |
| **multi** | `-compiler=multi`. Compiles each C file with sccz80 and 80cc, then keeps one body per function. See [Tool — zcc](Tool---zcc). |
| **vm1** | KR580VM1 CPU (`-mvm1`, `-clib=vm1`). 8080-compatible with extra ops and a second data bank. Do not `pop af` of unknown contents. See [KR580VM1](kr580vm1). |
| **zcc** | Front-end tool: compile, assemble, link, optional appmake. See [Tool — zcc](Tool---zcc). |
| **appmake** | Host tool that turns a raw binary into tape, disk, ROM, or hex forms. Often run via `-create-app`. See [Tool — appmake](Tool---appmake). |
| **pragma** | Compile-time option for the CRT or library (`-pragma-define:…`, `-pragma-redirect:…`). Classic list: [Classic--Pragmas](Classic--Pragmas). |
| **ndos** | Dummy fcntl library (`-lndos`). Satisfies link for `writebyte` and related stubs when you do not use real disk I/O. Many classic CLIBs link it by default. |
| **FCB** | CP/M File Control Block style host file I/O (unprefixed `open` / `read` / `write` on suitable newlib CP/M subtypes). |
| **FatFs** | Optional `f_*` file system stack (newlib). Installed via [z88dk-lib](Tool---z88dk-lib). See [File I/O and FatFs](Newlib_File_IO_and_FatFs). |
| **ticks** | Host CPU emulator and cycle timer (`z88dk-ticks`). See [Tool — ticks](Tool---ticks). |
| **ZCCCFG** | Environment variable. Must point at `z88dk/lib/config`. See [installation](installation). |

## Related

- [Home](Home)
- [Getting started](Getting-Started)
- [installation](installation)
- [Compilers](Compilers)
- [Headers: classic and newlib](Headers-Classic-vs-Newlib)
