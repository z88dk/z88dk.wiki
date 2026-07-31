<!--
  wiki-draft-status: verified
  audience: experienced
  phase: B
  verified-date: 2026-07-30
  truth: bin/z88dk-lib; README install paths
-->

# Tool — z88dk-lib

Installer for **third-party** libraries (FatFs, diskio, freertos packages, and similar).

## Usage (live)

```text

Z88DK-LIB v25141-6b30e0885e-20260716
Third Party Library Installer

Usage:

  z88dk-lib +target [flags] libname1 libname2 ...
  +target      : select target
  -f           : overwrite or delete files without confirmation
  -r, --remove : remove listed libraries from z88dk instead of adding

  z88dk-lib +target
  list installed libraries for target
```

## Install paths (README)

| World | Libraries | Headers |
|-------|-----------|---------|
| Classic | `lib/clibs/lib/<target>/` | `include/lib/<target>/` |
| Newlib | `lib/clibs/{sccz80,sdcc_ix,sdcc_iy}/lib/<target>/` | `include/_DEVELOPMENT/{proto,common}/lib/<target>/` |

Common headers under newlib are often generated from **proto** via m4.

## Related

- [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs)
- [Headers: classic and newlib](Headers-Classic-vs-Newlib)
- Package sources often: https://github.com/feilipu/z88dk-libraries
