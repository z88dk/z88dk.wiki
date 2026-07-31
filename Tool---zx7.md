<!--
  wiki-draft-status: verified
  audience: experienced
  phase: B
  verified-date: 2026-07-30
  truth: bin/z88dk-zx7
-->

# Tool — z88dk-zx7

Host-side **ZX7** compressor. Companion decompressors live in the z80 libraries.

```text
Usage: z88dk-zx7 [-f] [-b] input [output.zx7]
  -f      Force overwrite of output file
  -b      Compress backwards
ZX7: Optimal LZ77/LZSS compression by Einar Saukas
```

Related: `z88dk-dzx7`, [compress_zx7](compress_zx7), [Decompression](Decompression).
