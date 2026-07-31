<!-- draft:verified | prev:Tool---copt.original.md -->

# Tool — copt (`z88dk-copt`)

Peephole optimizer used on **compiler-generated** assembly (sccz80 and related flows). It is **not** a general formatter for hand-written library asm under `libsrc/`.

## How zcc uses it

`zcc` runs `z88dk-copt` with rule files such as `lib/z80rules.1`, `lib/z80rules.2`, `lib/z80rules.9` (exact set depends on CPU and compiler path). Control strength with **`-O`** (sccz80 path) and custom rules with **`-custom-copt-rules`**.

## Direct invocation

```text
z88dk-copt [-d] rulesfile < input.asm > output.asm
```

| Flag | Meaning |
|------|---------|
| `-d` | Debug: print replacements to stderr |

Without a rules file, the tool fails (it does not print a full CLI banner).

## Rule file shape (from man page)

Patterns are pairs of input lines and output lines separated by `=`, ended by a blank line. `%n` captures, `%%` is a literal `%`. Extended regex form `%"expr"n` is supported.

Full detail: `src/copt/copt.1` and `doc/copt.man` in the tree.

## Hard rule for library authors

Do **not** run copt over hand-maintained `libsrc` assembly as a “clean up” step. Copt rules are tuned for compiler output. Reformatting library sources to copt’s tab style is harmful.

## Related

- [Tool — zcc](Tool---zcc) (`-O`, `-Ch`, `-custom-copt-rules`)
- [Tool — sccz80](Tool---sccz80)
- Rule files: `lib/z80rules.*`
