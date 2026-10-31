# Tool — z88dk-zx0

Host-side **ZX0** compressor (optimal LZ77/LZSS-style format for small machines). Companion **decompressors** live in the z80 libraries (classic and newlib since v2.2).

## Host usage (live binary)

```text
z88dk-zx0 [-f] [-c] [-b] [-q] input [output.zx0]
  -f      Force overwrite of output file
  -c      Classic file format (v1.*)
  -b      Compress backwards
  -q      Quick non-optimal compression
```

Upstream-style default name is `input.zx0` when output is omitted (see `src/zx0/README.md`). The z88dk binary uses the flags above.

Decompress on the host with **`z88dk-dzx0`**.

## Target library

The decompressors are v2.2 in classic and in newlib. Forward data uses the v2 format. `-c` writes classic v1. Appmake can use zx0 for compressed ROM data sections.

## Related

- [Tool — zx7](Tool---zx7)
- [Decompression](Decompression)
- [compress_zx7](compress_zx7)
- `src/zx0/README.md`
