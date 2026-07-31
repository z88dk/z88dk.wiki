<!-- draft:verified -->

## Expressions
[[Top](Tool---z80asm)]

> Expression syntax for **`z88dk-z80asm`**. Cross-checked with live behaviour and `src/z80asm/CHANGES.md`. Tool and source win on conflict.

*z80asm* accepts expressions in both directives and assembly instructions. The expressions may be required to be constant, i.e. evaluated at assembly time, or non-constant, i.e. evaluated by the linker.

Address differences that the assembler can prove constant are folded at assembly time (changelog #1574 / #2146). Expressions that depend on one symbol and `ASMPC` are handled carefully at link time (changelog #2469).

### Operators

The expressions follow closely the C-standard with a few additions.

The operators in descending precedence order are:

| Operators | Description | Assoc |
| --- | --- | --- |
| `+` `-` `!` `~` `(...)` `[...]` | Unary plus/minus, logical NOT, binary NOT, grouping | right |
| `**` | Power | right |
| `*` `/` `%` | Multiply, divide, remainder | left |
| `+` `-` | Add, subtract | left |
| `<<` `>>` | Shift left, shift right | left |
| `=` `==` `!=` `<>` `<` `<=` `>` `>=` | Comparisons | left |
| `&` | Binary AND | left |
| `\|` `^` | Binary OR, binary XOR | left |
| `&&` | Logical AND | left |
| `\|\|` | Logical OR | left |
| `?` `:` | Ternary conditional | right |

### Numbers

The assembler accepts numbers in decimal, hexadecimal and binary. Different syntax is allowed to simplify porting of code written for other assemblers. Some of the prefix characters are also used as operators; in this case a space may be needed after the prefix to define it as an operator:

```
   ld a, %10     ; A = 2 (10 binary)
   ld a, 12 % 10 ; A = 2 (remainder of 12 divided by 10)
```

All expressions are computed as signed integers with the host platform's integer size (32-bit or 64-bit in the most common platforms).

**Decimal** numbers are a sequence of decimal digits (`0..9`). Leading zeros are insignificant - note the difference from C, where a leading zero means octal. **z80asm does not treat a leading zero as octal.**

```
  ld a, 99
```

**Hexadecimal** numbers are a sequence of hexadecimal digits (`0..9` and `A..F`, case-insensitive), either prefixed or suffixed with an hexadecimal marker. If the marker is a suffix, and the number starts with a letter, then a leading zero has to be added.

```
  ld a, $FF
  ld a, 0xFF
  ld a, 0FFh
```

**Binary** numbers are a sequence of binary digits (`0..1`), either prefixed or suffixed with a binary marker.

```
  ld a, %11
  ld a, @11
  ld a, 0b11
  ld a, 11b
```

Binary numbers can be specified as **bitmaps**, with `#` as `1` and `-` as `0`, using the binary prefix (`@` or `%`) immediately followed by a double-quoted string of hashes and dashes.

```
  defb @"---##---"
  defb @"-##--##-"
  defb %"-##-----"
  defb %"-##-----"
  defb @"-##--##-"
  defb @"---##---"
```

See also the fuller number notes on [input format](Tool---z80asm---input-format).

### Character constants

A character enclosed in single-quotes can be used to represent the character code.

```
  defb 'A'
```

### ASMPC

`ASMPC` can be used in an expression to represent the address of the current instruction. The value will be resolved during linking when it is not a pure assembly-time constant.

### Condition codes (not operators)

Names such as **`EQ`**, **`NE`**, **`LTU`**, **`LEU`**, **`GTU`**, **`GEU`** are **condition codes** for instructions that take a flag condition (changelog 2023-09-12). They are not arithmetic operators in the table above. Example: `jp EQ,label`.

### Related

* [input format](Tool---z80asm---input-format)
* [directives](Tool---z80asm---directives)
