<!-- draft:verified | prev:Tool-z88dk-dis.original.md -->

# Tool — dis (`z88dk-dis`)

Multi-CPU disassembler. Can load symbol/map files for named labels.

## Help path

Bare invocation prints usage. Do not assume a uniform `-h` flag.

```text
z88dk-dis -mz80 program.bin
z88dk-dis -x program.map -o 0x8000 -s 0x8000 program.bin
```

## Live usage text

```text
z88dk disassembler

z88dk-dis [+target] [options] [file]

  +target        Enable extended disassembly for target
  -x <file>      Symbol file to read
                 Use before -o,-s,-e to enable symbols
  -o <addr>      Address to load code to
  -s <addr>      Address to start disassembling from
  -e <addr>      Address to stop disassembling at

  -k <count>     Skip count bytes in the input file
  -mz80          Disassemble z80 code
  -mz180         Disassemble z180 code
  -mez80_z80     Disassemble ez80 (short) code
  -mez80         Disassemble ez80 ADL code
  -mz80n         Disassemble z80n code
  -mr2ka         Disassemble Rabbit 2000A code
  -mr3k          Disassemble Rabbit 3000 code
  -mr4k          Disassemble Rabbit 4000 code
  -mr5k          Disassemble Rabbit 5000 code
  -mr6k          Disassemble Rabbit 6000 code
  -mr800         Disassemble R800 code
  -mgbz80        Disassemble Gameboy z80 code
  -m8080         Disassemble 8080 code (with z80 mnemonics)
  -m8085         Disassemble 8085 code (with z80 mnemonics)
  -mkc160        Disassemble KC160
  -mkc160_z80    Disassemble KC160 in Z80 mode
```

## Notes

1. Put **`-x` map/symbol** before `-o` / `-s` / `-e` when you want symbols applied to those addresses.
2. CPU flags use the **`-m…`** form (for example `-m8085`, `-mz80n`), same family as ticks/zcc naming.
3. Optional `+target` enables extended target-aware disassembly when supported.

## Related

- [Tool — ticks](Tool---ticks)
- [Tool — z80asm](Tool---z80asm)
