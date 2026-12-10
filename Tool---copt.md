# Tool — copt (`z88dk-copt`)

Peephole optimizer used on **compiler-generated** assembly (sccz80 and related flows). It reads assembly on **stdin**, applies pattern → replacement rules from named files, and writes improved assembly on **stdout**.

It is **not** a general formatter for hand-written library asm under `libsrc/`.

## How zcc uses it

`zcc` runs `z88dk-copt` with rule files such as `lib/z80rules.9`, `lib/z80rules.2`, `lib/z80rules.1` (exact set depends on CPU, compiler, and `-O`). Control strength with **`-O`** (sccz80 path) and **`-custom-copt-rules`**.

Typical classic sccz80 order (defaults in `src/zcc/zcc.c`):

| Peephole `-O` | Rule set (order matters) |
|--------------:|--------------------------|
| 0 | `z80rules.9` |
| 1 | `.9` + `.1` |
| 2 (common default) | `.9` + `.2` + `.1` |
| 3+ | `.9` + `.2` + `.1` + `.0` |

Then, only when `--opt-code-speed=inlineints`/`all` asks for call-site inlining: `lib/sccz80_inline_common`. Target/CPU extras and user `-custom-copt-rules=` apply in both cases.

Also, when present: `z80rules.8` on the sccz80 **inline ints** path only; target/CPU extras; user `-custom-copt-rules=`.

| File | Role |
|------|------|
| `z80rules.9` | Intrinsics / RST-style substitutions (first) |
| `z80rules.2` | Aggressive / higher-O peepholes |
| `z80rules.1` | Large main sccz80 set |
| `z80rules.0` | Extra patterns at high `-O` |
| `z80rules.8` | Inline common helpers (not default `-O2`) |
| `lib/sccz80_inline_common` | sccz80 call-site helper inlines — only with `--opt-code-speed=inlineints`/`all`, never by default |

The narrow byte path (byte-width `^`/`|`/`&`/shifts emitted by sccz80 codegen itself) is default behavior, not an inline: the inline file only expands call points. Other compilers use other sets (`lib/sdcc/…`, `80cc_rules.1`, `clang_rules.1`, …).

## Direct invocation

```text
z88dk-copt -m8085 [-d] lib/z80rules.9 lib/z80rules.2 lib/z80rules.1 \
  < input.asm > output.asm
```

| Flag | Meaning |
|------|---------|
| `-d` | Debug: print replacements to stderr |
| `-mCPU` | Sets `%cpu` checks in rules |

Without a rules file, the tool fails (no full CLI banner).

## Rule file shape

Patterns are input lines, then `=`, then output lines, ended by a blank line. `%n` captures; `%%` is literal `%`. Extended regex form `%"expr"n` is supported. See `src/copt/copt.1`.

## Hard rule for library authors

| Fact | Consequence |
|------|-------------|
| Library `.asm` under `libsrc/` is assembled directly | copt **never** runs on it in the normal build |
| Dead moves stay dead | Write clean sequences yourself |
| Whitespace | Match the **target file** (classic libsrc often uses spaces). copt rules and sccz80 dumps use **tabs** for matching compiler output only |
| Reformatting library sources to “copt style” | Harmful and wrong pipeline |

Semantic lessons from the rules still apply by hand: drop copy-back no-ops (`ld b,a` / `ld a,b` → keep one), drop dead second loads into the same destination.

Expect **no change** if you feed space-indented, commented library asm into tab-oriented compiler rules — that is expected.

## Related

- [Tool — zcc](Tool---zcc) (`-O`, `-Ch`, `-custom-copt-rules`)
- [Tool — sccz80](Tool---sccz80)
- [Tool — ticks](Tool---ticks) (measure after a real library edit)
- Rule files: `lib/z80rules.*`
