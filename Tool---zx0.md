<!--
  wiki-draft-status: verified
  audience: experienced
  phase: B
  verified-date: 2026-07-30
  truth: bin/z88dk-zx0
-->

# Tool — z88dk-zx0

Host-side **ZX0** compressor. Companion decompressors live in the z80 libraries.

```text
Usage: z88dk-zx0 [-f] [-b] [-q] input [output.zx0]
  -f      Force overwrite of output file
  -b      Compress backwards
  -q      Quick non-optimal compression
ZX0 v1.5: Optimal data compressor by Einar Saukas
```

Related: `z88dk-dzx0` (decompress on the host), library decompressors in the target libs.

## Related

- [compress_zx7](compress_zx7) (related wiki page name for zx7 library notes)
- [Decompression](Decompression)
