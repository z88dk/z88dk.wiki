# Tool — z88dk-80cc

Alternate small-C style compiler. Select with **`-compiler=80cc`** on the zcc line.

## Capability summary

| | |
|--|--|
| Role | A/B codegen vs sccz80; some float benchmarks |
| Not | Full day-to-day replacement for sccz80/zsdcc |
| CPUs | `-m8080`, `-m8085`, `-mvm1`, `-mgbz80`, `-mz80`, and the rest of live `-h` |
| Internals | `src/80cc/DESIGN_INDEX.md` and `src/80cc/OPTIONS.md` (opt names, ADRs). Do not treat that tree as user wiki |

`zcc --opt-code-size` passes `--opt-code-size` to 80cc. 80cc then uses a helper call when that call is shorter than the inline code.

## Help (live)

Run `z88dk-80cc -h` on your install. CPU list on this tree includes `-mvm1`.

```text
80cc - z80 family Crosscompiler   Version: 25461-415806f08c-20260813
(C) 1980-2026 Cain, Van Zandt, Hendrix, Yorston, z88dk
Usage: z88dk-80cc [flags] [file]
   -v -verbose                  Be verbose
   -h -help                     Show this help page
   -o -output                   Set the output filename

CPU Targetting:
      -m8080                    Generate output for the i8080
      -m8085                    Generate output for the i8085
      -mez80_z80                Generate output for the ez80 in z80 mode
      -mz80                     Generate output for the z80
      -mz80n                    Generate output for the z80n
      -mz180                    Generate output for the z180
      -mr2ka                    Generate output for the Rabbit 2000A
      -mr3k                     Generate output for the Rabbit 3000
      -mr4k                     Generate output for the Rabbit 4000
      -mr6k                     Generate output for the Rabbit 6000
      -mgbz80                   Generate output for the Gameboy CPU
      -mkc160                   Generate output for the KC160
      -mr800                    Generate output for the R800
      -mvm1                     Generate output for the KR580VM1

Language options
      -unsigned                 Make all types unsigned
      --std                     =<standard> The C standard: c89, c99, c11, c17, c23, c2y: The default is c23
      --no-c23                  Treat bool, static_assert, constexpr, true, false, nullptr and digit separators as plain identifiers/errors (older code)
      --reject                  =<list> Reject named language features (comma-separated) that are accepted by default. A name is one feature (case-ranges, elvis, hex-float, countof, octal-prefix, delimited-escapes, utf8-identifiers, kr-definition, empty-parameter-list) or a group: gnu (GNU extensions), c23, c2y, removed-in-c23 (features removed in C23 but still accepted with a warning). `all` rejects every one. The error says which name to pass.

Code generation options
      --disable-builtins        Disable builtin functions
      -params-offset            =<num> Base offset for the function parameters (default: 2)
      -math-z88                 (deprecated) Make FP constants match z88
      -banked-style=regular     Use regular banked calling style
      -banked-style=ti          Use ticalc banked calling style
      -fp-exponent-bias         =<num> FP exponent bias (default: 128)
      -fp-mantissa-size         =<num> FP mantissa size (default: 5 bytes)
      -fp-mode=z80              Use 48 bit doubles
      -fp-mode=ieee             Use 32 bit IEEE doubles
      -fp-mode=mbf32            Use 32 bit Microsoft Binary format
      -fp-mode=mbf40            Use 40 bit Microsoft binary format
      -fp-mode=mbf64            Use 64 bit Microsoft binary format
      -fp-mode=z88              Use 40 bit z88 doubles
      -fp-mode=am9511           Use 32 bit AM9511 doubles
      -standard-escape-chars    Use standard mappings for \r and \n (inert — escapes are always standard)
      -set-r2l-by-default       Use r->l calling convention by default
      --constseg                =<name> Set the const section name
      --codeseg                 =<name> Set the code section name
      --bssseg                  =<name> Set the bss section name
      --dataseg                 =<name> Set the data section name
      --initseg                 =<name> Set the initialisation section name
      -gcline                   Generate C_LINE directives
      --opt-disable             =<list> Disable named optimisations (comma-separated). `all` disables every one; pattern:<name> disables one IR pattern-matcher entry. Every name is listed and described in src/80cc/OPTIONS.md; the same registry is reachable as IR_OFF=<list> in the environment, which is how the corpus scans measure it. Useful for bisecting miscompiles.
      --opt-code-speed          Bare --opt-code-speed (=all) expands x / 10 inline instead of calling the divide helper; other values are accepted and ignored
      --opt-code-size           Prefer shorter library-helper calls to longer inline sequences (slower)
      --opt-jr-uncond           Relax unconditional jp to jr on every CPU that has jr (smaller, slower on z80/z80n); implied by --opt-code-size
      --ast-print               (experimental) Build the AST per function, print it to stderr, and skip code generation
      --ast-print-types         (experimental) Decorate the AST print with type/qualifier/attribute info; implies --ast-print

Frame pointer / index-register reservation:
      -fframe-pointer           Use IX as a frame pointer (address locals via ix+d); default where IX exists (a function is re-rendered against sp when that is smaller or faster)
      -fomit-frame-pointer      Omit the frame pointer; address locals via sp
      --reserve-regs-iy         Reserve IY: never use it for residency (leaves at most one index register)
      --reserve-regs-ix         Reserve IX: never use it (selects sp-mode; a later -fframe-pointer overrides)
      --reg-index-invariant     Hold a loop-invariant in the spare index register (IX in sp-mode, IY in fp-mode)
      --no-reg-index-invariant  Disable the spare-index-register loop-invariant resident
      --reg-iy-half             (experimental) Hold a second loop-carried word in IY via index-half ops (ld iyl,c / sub iyl); sp-mode, z80/z80n only — undocumented opcodes, IY is callee-saved
      --no-reg-iy-half          Disable the index-half IY residency
      --exx                     (experimental) Hold a loop-invariant in the exx/alt register set (sp-mode, z80/z80n)
      --no-exx                  Disable exx/alt register-set residency
      --byte-resident           Keep a hot loop-carried char accumulator in a byte register
      --no-byte-resident        Disable byte-register residency for char accumulators
      --word-resident           Keep a hot loop-carried int accumulator in the DE register pair
      --no-word-resident        Disable word-register residency for int accumulators
      -zcc-opt                  Location for zcc_opt.def

Error/warning handling:
      -stop-on-error            Stop on any error
      --old-diagnostic-format   Use old style diagnostic messages
      -W                        <type> Enable a class of warnings

Debugging options
      -debug-defc               Create sdcc-compatible cdb debug info (defc __CDBINFO__)
      -cc                       Intersperse the assembler output with the source C code
      -intlog                   =<val> Enable some extra logging
      -ext                      =<ext> Set the file extension for the generated output
      -D                        Define a preprocessor directive
      -U                        Undefine a preprocessor directive
      -I                        Add an include path (forwarded to the preprocessor)
      --c1mode                  Input is already preprocessed; skip the internal ucpp invocation
      --lex-only                Dump token stream from the internal tokeniser to stdout and exit (Phase L2)
      --cpp                     =<path> Override the preprocessor binary (default z88dk-ucpp)

Assignments can either be = or as next argument

Options:
```

## Related

- [Compilers](Compilers)
- [Tool — zcc](Tool---zcc)
