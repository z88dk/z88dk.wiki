<!-- draft:verified | prev:Tool-z88dk-gdb.original.md -->

# Tool — gdb (`z88dk-gdb`)

GDB client for z88dk. Connects to a gdbserver (emulator or hardware) for source-level style debugging with symbol files.

## Live usage text

```text
----------------------------------
z88dk-gdb, a gdb client for z88dk.
----------------------------------

See the following for a list of compatible gdb servers: https://github.com/z88dk/z88dk/wiki/Tool-z88dk-gdb

Usage: z88dk-gdb -h <connect host> -p <connect port> -x <debug symbols> [-x <debug symbols>] [-v]
   or: z88dk-gdb -d <device> -x <debug symbols> [-x <debug symbols>] [-v]
```

## Quick forms

```text
z88dk-gdb -h <host> -p <port> -x <symbols>
z88dk-gdb -d <device> -x <symbols>
```

`-v` increases verbosity. You may pass more than one `-x` symbol file.

## Related

- [Tool — ticks](Tool---ticks) (local cycle emu / debugger)
- Compatible servers: see project issues/docs for current list; confirm against your emulator version.
