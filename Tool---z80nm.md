<!-- draft:verified | prev:Tool---z80nm.original.md -->

# Tool — z80nm (`z88dk-z80nm`)

List symbols and contents of a **z80asm** library or object file.

## Help path

There is no useful `-h`. Run with no valid args, or pass a library:

```text
z88dk-z80nm library.lib
z88dk-z80nm -a library.lib
```

## Live usage text

```text
Usage z88dk-z80nm [-a][-l][-e][-c] library
Display the contents of a z80asm library file

-a	Show all
-l	Show local symbols
-e	Show expression patches
-c	Show code dump
```

| Flag | Meaning |
|------|---------|
| `-a` | Show all |
| `-l` | Show local symbols |
| `-e` | Show expression patches |
| `-c` | Show code dump |

## Related

- [Tool — z80asm](Tool---z80asm)
- [Tool — zobjcopy](Tool---zobjcopy)
