<!-- draft:verified | body mostly imported; maths 8085 updated 2026-07-31 -->

# Classic 8080 / 8085

After a few decades of not supporting 8080 code generation, z88dk can once again generate code that will run on 8080 and 8085 based computers.

The z88dk classic library also supports compiler intrinsic (`l_`) functions optimised for 8080, 8085, gbz80, or z80 CPUs. Specifically, the 8085 instruction extensions to the 8080 instruction set are supported and are used where appropriate, and gbz80 specific instructions are also issued where appropriate.

## Supported targets

### 8080 CPU targets

* [PMD85](Platform---PMD85)
* [Vector06c](Platform-Vector06c)
* [Corvette](Platform---Corvette)
* [Mikro 80](Platform--Mikro80)
* [Specialist](Platform--Special)
* [DAI](Platform---Dai)
* [Radio 86](Platform--Radio86)
* [Altair 8800](Platform--Altair8800)
* [LVIV](Platform---Lviv)
* [Krokha](Platform--Krokha)
* [Sol20](Platform---Sol20)

Additionally, the CP/M target can generate 8080 binaries. To do so, add the option `-clib=8080` to the command line. For example:

```
zcc +cpm -clib=8080 adv_a.c
```

A .bin file will be generated that should run on 8080 based CP/M machines.

### 8085 CPU Targets

 * [TRS80 Model 100](Platform---M100)
 * [Micro85](Platform--Micro8085)
 * RC2014 using the [8085 CPU Module](https://feilipu.me/2021/08/15/8085-cpu-on-the-z80-bus/)

The RC2014-8085 support consists of two subtypes specifically for use with the 8085 CPU Module.

The `basic85` subtype produces a HEX file for use with the [Microsoft Basic ROM](https://github.com/feilipu/NASCOM_BASIC_4.7) (the appropriate floating point library can be linked for use either with or without the APU Module), and can be uploaded to the RC2014 using the `HLOAD` Basic keyword.

Additionally, both the RC2014 `basic` and `basic85` subtypes are supported by the `z88dk-ticks` emulator. Where the resulting binary just needs to be titled `rc2014.bin`, and emulated with the correct machine type.
```
zcc +rc2014 -subtype=basic85 my_c_file.c my_asm_file.asm -o my_hex_file -create-app
```
The `acia85` subtype produces a HEX ROM file that provides serial interfaces using the RC2014 ACIA Serial Module.
```
zcc +rc2014 -subtype=acia85 my_c_file.c my_asm_file.asm -o my_hex_rom_file -create-app
```

## Limitations

The 8080/5 CPU implements a subset of the z80 instruction set that the compilers and libraries within z88dk have traditionally targeted. As a result not all features are available. If you use a feature that is not available then your program will fail to link.

### `<stdio.h>`

The following features from `<stdio.h>` are not available in the 8080/5 library:

* `funopen()` and stdio pluggable device support
* Floating point support for the `scanf` family

### `<stdlib.h>`

The following features from `<stdlib.h>`are not available in the 8080/5 library:

* z88dk extension: `extract_bits`
* `qsort()`
* `bsearch()`

### `<math.h>`

Classic float support for 8080/8085 is **library-specific**. Prefer the zcc **aliases** in [`lib/config/alias.inc`](https://github.com/z88dk/z88dk/blob/master/lib/config/alias.inc) so `@{ZCC_LIBCPU}` picks the right product (with `-clib=8085` / `-m8085` that means the `*_8085` library name when one exists).

#### Shared 8080 and 8085 software floats

| Library | Alias (typical) | Notes |
|---------|-----------------|--------|
| **mbf32** | `--math-mbf32` | Microsoft BASIC 32-bit FP; products include **`mbf32_8080`** and **`mbf32_8085`** |
| **dai32** | `--math-dai32` | From the [DAI](Platform---Dai) ROM; classic product naming via `daimath32@{ZCC_LIBCPU}` |

#### 8085 only — math32 (full IEEE) and math16 (adjunct)

| Library | Role | Alias | Product in this tree | 8080? |
|---------|------|-------|----------------------|-------|
| **math32** | **Full** IEEE-754 single main library | **`--math32`** | **`math32_8085.lib`** | **No** — no `math32_8080` |
| **math16** | **Adjunct** half-float (needs a full lib for stdio) | **`--math16`** | **`math16_8085.lib`** | **No** — no `math16_8080` |

- Link on 8085 with **sccz80** or **80cc** and **`-clib=8085`** (or another 8085 classic recipe). **zsdcc is Z80-class only**.
- Aliases expand to `-lmath32@{ZCC_LIBCPU}` / `-lmath16@{ZCC_LIBCPU}` (plus defines). There is **no** separate `--math32_8085` flag; the CPU comes from the CLIB / `-m8085`.
- **math32** is a full main float package (IEEE single; small exceptions on non-normals and minor rounding). On 8085 it is a stack-based core (no alternate register set / index registers; 8085 extended ops). Details: [math32](Math32), [Classic Maths Libraries](Classic--Maths-Libraries), tree `libsrc/math/float/math32/` (see `asm/8085/`).
- **math16** is only an adjunct. For printf / format conversion link a full library as well, e.g. **`--math32 --math16`**. Details: [math16](Math16).

Smoke-tested on this tree (changelog v2.5 / 2026-07):

```text
zcc +cpm -clib=8085 --math32 -vn hi.c -o m32_85
zcc +cpm -clib=8085 --math16 -vn hi.c -o m16_85
```

Benchmarks (8085 TIMER rows): [Benchmarks](Benchmarks), `support/benchmarks/`.

#### 8085 hardware APU

The RC2014 8085 has access to the **`am9511_8085`** maths library when it is equipped with an APU Module (`--math-am9511` → `am9511_8085` with `-clib=8085`). This supports `long` and `float` via the APU and can outperform software floats for suitable workloads.

### `<games.h>`

[putsprite()](https://github.com/z88dk/z88dk/wiki/Classic-Monochrome-Graphics#void-putspriteint-ortype-int-x-int-y-void-sprite) is not available on all 8080/5 targets. It is available on the following targets:

- Lviv/Lvov PK-01
- Mikro 80 - currently broken (as of 21 July 2026), use nightly build 2026-07-01
- PMD85 
- Специалист/Specialist
- Вектор-06Ц/Vector06c

Limited support:

- TRS80 M100, & Kyotronic compatibles (no XOR)

Not yet available:
- Krokha (tiny)

### z88dk extension libraries

The following extension libraries are not available in the 8080/5 library:

* Allocation: balloc
* Algorithm/adt: All
* Debug library

### Compiler support

**sccz80** generates 8080 and 8085 code for classic recipes (`-clib=8080`, `-clib=8085`, and 8085 target subtypes).

**80cc** can also be used on classic 8085 float benches (`-compiler=80cc -clib=8085`) where validated — see [Benchmarks](Benchmarks).

**zsdcc** does **not** target 8080/8085 as a CPU for these classic float libraries.

## Related

- [Classic Maths Libraries](Classic--Maths-Libraries)
- [math32](Math32) · [math16](Math16)
- [Platform — CPM](Platform---CPM) (`-clib=8085`)
- [Platform — RC2014](Platform---RC2014) (`-subtype=acia85` / `basic85`)
- [Compilers](Compilers)

