<!-- draft:verified -->

## Environment
[[Top](Tool---z80asm)]

> Checked against `src/z80asm` (`Z80ASM_ENVVAR`, library search) and live `z88dk-z80asm` (build id in `z88dk-z80asm -h`). Prefer source and `-h` if this page drifts.

### Active environment variables

*z80asm* reads these environment variables, if present:

| Variable | Role |
|----------|------|
| **`Z80ASM`** | Space-separated list of command line options passed to every invocation of *z80asm*. Useful to force `-v` under tools that call the assembler, for example: `Z80ASM=-v zcc [options] [files]` |
| **`ZCCCFG`** | Points at the directory where `zcc` keeps configuration files (`…/lib/config`). *z80asm* searches the **parent** of this directory for libraries when resolving default library paths (see source: current dir, exe path, `exe/../lib`, then `ZCCCFG/..`) |

### Expansion in file names

In the command line and in project list files (`@file`), *z80asm* expands `${ENVVAR}` inside file names. Example: `${ARCH}/printf` uses the value of environment variable `ARCH` as a path prefix.

### Removed / no longer used

From product `changelog.txt` / historical assembler notes (do **not** rely on these):

| Variable | Status |
|----------|--------|
| `Z80_OZFILES` | No longer used |
| `Z80_STDLIB` | No longer used |

If you find old scripts setting those, switch to **`ZCCCFG`**, **`-L`**, and explicit **`-l`** libraries.

### Related

* [command line](Tool---z80asm---command-line) — full flags
* [Tool — zcc](Tool---zcc) — how the front end sets `ZCCCFG` and `-Ca` / `-Cl`
