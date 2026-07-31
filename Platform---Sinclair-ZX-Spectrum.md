<!-- draft:verified -->

# ZX Spectrum Platform (`+zx`)

![](images/platform/spectrum.jpg)

## Not the Spectrum Next

| | **This page: Spectrum 48/128** | **Spectrum Next** |
|--|-------------------------------|-------------------|
| `zcc` target | **`+zx`** only | **`+zxn`** only |
| Config file | **`lib/config/zx.cfg`** | **`lib/config/zxn.cfg`** |
| Default CPU | Z80 (classic recipes) | **`-mz80n`** in zxn OPTIONS |
| Default CLIB | classic **`default`** | newlib **`sdcc_iy`** |
| Appmake family | **`+zx`** / `-Cz+zx` | **`+zxn`** / `-Cz+zxn` |

Do **not** copy `+zxn` subtypes (`nex`, `snx`, `dotn`, …) onto `+zx`. Do **not** assume Next defaults on this target. Next docs: [Platform — ZX Spectrum Next (zxn)](Platform---ZX-Spectrum-Next-zxn) (flags) · [Sinclair ZX Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) (classic narrative). Also related: [Timex TS2068](Platform---Timex-TS2068) (`+ts2068` — third config).

Confirm every flag with:

```text
zcc +zx -h
```

## Reference card (`lib/config/zx.cfg`)

| Item | From `zx.cfg` |
|------|----------------|
| **Target** | `+zx` |
| **Classic CRT0** | `lib/target/zx/classic/spec_crt0` |
| **Default OPTIONS** | `-clib=default -subtype=default`; defines `__SPECTRUM` / `__Z80`; `-Ca-I…/lib/target/zx/def` |
| **Classic CLIB** | `default` → `-lzx_clib -lndos`; `ansi` → same + ansiterminal; `noclib` → no clib / no ndos |
| **Newlib CLIB** | `new` (sccz80), `sdcc_ix`, `sdcc_iy` → `-lzx`, CRT `libsrc/newlib/target/zx/zx_crt.asm.m4`, headers `include/_DEVELOPMENT/common/` |
| **Math (classic native)** | `Z88MATHLIB=mzx` / `Z88MATHFLG` with `__MATH_ZX` |
| **Key optional `-l` (disk)** | `-lesxdos`, `-lp3`, `-lzxmdv`, `-lzxbasdrv`, … (override default **ndos** stubs) |
| **Appmake via subtype** | see subtypes table below (`-Cz+zx`, `+rom`, `+zxvgs`, …) |

Tree paths for this target only: `libsrc/target/zx/`, `libsrc/newlib/target/zx/`, `include/arch/zx/`.

## Hardware

* Z80 @ 3.54 MHz
* 48/128k RAM
* AY-3-891x (128k models only)

## Classic and newlib

| World | How | Notes |
|-------|-----|--------|
| **Classic** (default) | `-clib=default` (or omit) | Main Spectrum port; examples below |
| Classic ANSI | `-clib=ansi` | VT100-style driver |
| Classic no clib | `-clib=noclib` | No default C library |
| **Newlib** | `-clib=new`, `sdcc_ix`, or `sdcc_iy` | CRT under `libsrc/newlib/target/zx/`; headers under `include/_DEVELOPMENT/common/` |

Classic **`default`** and **`ansi`** CLIBs link **`-lndos`** automatically (`lib/config/zx.cfg`): dummy fcntl stubs so console-only programs (for example `printf`) link without a disk driver. Real file I/O needs a filesystem library on the command line — **`-lesxdos`**, **`-lp3`**, **`-lzxmdv`**, **`-lzxbasdrv`**, and so on. User `-l…` libraries are searched before the default `-lndos`, so a normal `zcc +zx -lp3 …` build uses the real driver. Do not put **`-lndos` before** a real FS library on the command line if you want disk I/O; prefer **one** backend.

### Subtypes (classic / shared appmake)

From `zx.cfg` (see also `zcc +zx -h`):

| Subtype | Role |
|---------|------|
| `default` | `.tap` via `+zx` |
| `wav` / `turbo` | Audio cassette images |
| `rom` / `if2` | 16K ROM / Interface 2 style |
| `sna` | Snapshot |
| `bin` | Raw binary packaging |
| `plus3` | Bootable +3 disc |
| `dot` / `dotx` | esxDOS DOT commands |
| `zxvgs` | ZXVGS packaging |
| `none` | No appmake subtype |

## Classic library support (`+zx`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics (optional colour lores via `<zxlowgfx.h>` / related)
* [x] Hires graphics
* [x] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [x] Arkos2 Player (AY)
    * [x] WYZ Player (AY)
    * [x] Vortex tracker (AY)
* [x] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [x] File I/O (with `-lesxdos`, `-lp3`, `-lzxmdv`, Basic driver, … — not ndos alone)
* [x] Far heap
* [x] Interrupts
* [x] RS232 (selected rs232*.lib at link)

## Additional libraries

* [x] BIFROST*2 - `<arch/zx/bifrost2.h>`
* [x] BIFROST*L - `<arch/zx/bifrost_l.h>`
* [x] BIFROST*H - `<arch/zx/bifrost_h.h>`
* [x] NIRVANA+ - `<arch/zx/nirvana+.h>`
* [x] NIRVANA- - `<arch/zx/nirvana-.h>`
* [x] SP1 - `<sprites/sp1.h>`

# Compilation

    zcc +zx -create-app adv_a.c

A `.tap` file is produced (suitable for emulators). Classic `default` / `ansi` already supply **`-lndos`**; an explicit `-lndos` is optional. For disk I/O, add a real FS library (see below) instead of relying on the stubs.

Newlib example (zsdcc, preferred iy model when using zsdcc):

    zcc +zx -clib=sdcc_iy -create-app prog.c

## Audio file generation

To get an audio file ready for the real hardware use the following command:
    zcc  +zx -clib=ansi -lm -create-app -subtype=wav program.c

Same as above but in turbo tape mode:
    zcc  +zx -clib=ansi -lm -create-app -subtype=turbo program.c

## Creating a bootable +3 disc

    zcc +zx -create-app adv_a.c -subtype=plus3

This command will create a bootable +3 disc suitable for autoloading from the main menu. For +3DOS file I/O in the program itself, also link **`-lp3`**.

## Making a ROM

    zcc  +zx -subtype=rom -lm -create-app program.c

This command will compile the program at location '0', inserting a simplified interrupt handler (for the timer) and putting the system and the global variables just after the screen memory, appmake will be invoked to provide a 16K data block, fixed size. The image is suitable for burning onto an cartridge for use with Interface2.

Under some condition, with lots of preset data is provided, an option permits to compress the default values before storing them in the ROM:   -pragma-define:CRT_MODEL=2

## +3 Locomotive CP/M

    zcc  +cpm -startup=3 -lzxcpm -lm -create-app program.c

This command will compile the program in [CP/M](Platform---CPM) mode permitting the use of some of the ZX Spectrum sound and graphics extensions.

## 128k program generation

The classic +zx supports using the 128k banks for either code or data. When placing code, there is an assumed split of the memory space. If we take the default configuration where z88dk compiles to address `$8000`:

```
8000 - bfff = common page - contains library support routines
c000 - ffff = banks are paged in here
```

To place functions into banks, you should use the #pragma bank NN directive, where NN is a decimal number between 0 and 7.

Take care when placing data/code into banks - some of the banks are already used in the regular 48k address space.

z88dk supports generating .TAP files containing banked data in addition to +3 disc images.

Due to technical reasons, the loader is always present within the crt0 (even when it is inert), to remove this code if you are tight for space add the option: `-pragma-define:CRT_DISABLELOADER=1`

## Using contended memory

By default, z88dk compiles programs to address 32768, a different address can be used with `-pragma-define:CRT_ORG_CODE=nnnn`. Should `nnnn` be below 32768 then a section named `CONTENDED` is made available.

You can place data (for example level data) into these banks by using [pragmas](Classic--Pragmas#controlling-the-output-section-names) to adjust the sections that are populated by the compiler.

# Library support

## Console driver modes

### The standard ZX Spectrum console driver

The ZX console driver extends the [Generic Console](Classic-GenericConsole) and adds the following codes:

```
1,64	  - Switch to 64 column mode
1,32	  - Switch to 32 column mode
2,hh,ll   - Set the address of the 32 column font. ll is low byte, hh = high
	    byte. By default this points to the ROM font at 15616
18,x	  - Turn flash on/off (x=49/48 ('1'/'0')
19,x	  - Turn on/off bright 
```

All the commands, except for the font address can be embedded in strings using either octal or hexadecimal representation. Address changes can be sent either using fputc() or using printf with the address as parameters.

Characters greater than 127 are interpreted as udgs in 32 column mode.

It is recommended that the utility functions in `<conio.h>` are used to change text colours etc. Colours are indexed as per the colours in `<conio.h>`, to switch to native colour indices you can add the following option to the compile: `-pragma-define:CLIB_CONIO_NATIVE_COLOUR=1`

The screen scrolls when line 24 is "hit", the routine used is at address 3582 in the 48k ROM. To synchronise the colours between BASIC and a z88dk program, add the option `-pragma-export:__zx_console_attr=0x5C8D`

#### Fonts

By default the screen driver uses the ZX font for 32 column display and a custom one for 64 column
display. These can be easily changed at command line using a pragma directive:

    -pragma-redirect=CRT_FONT=<some label>

Or for the 64 column font:

    -pragma-redirect=CRT_FONT_64=<some label>

Some extra fonts are included within the classic library ZX library and can be activated using the
following pragma directives:

    -pragma-redirect=CRT_FONT=_font_8x8_bbc_system
    -pragma-redirect=CRT_FONT=_font_8x8_clairsys
    -pragma-redirect=CRT_FONT=_font_8x8_clairsys_bold

Alternatively, the font can be switched at runtime using the 0x02 escape code detailed earlier - to change the 32 column font, switch to 32 column mode and
similarly switch to 64 column mode to change the 64 column font.

The available fonts can be seen in the screenshots below:

![](images/platform/fonts/font1.png)
![](images/platform/fonts/font2.png)
![](images/platform/fonts/font3.png)
![](images/platform/fonts/font4.png)
![](images/platform/fonts/font5.png)

### The ROM driver

The classic library can alternatively use the rst 16 routine within the ZX ROM. This is a compile time option and can be selected by adding the following to the command line:

    -pragma-redirect:fputc_cons=fputc_cons_rom_rst

The routine disables the scroll? feature and naturally supports all of the standard ZX control codes. ASCII value 0x0a (10) is mapped through to 0x0d (13) for line return compatibility. In this mode, only the standard 24/26 UDGs are supported.

### The FZX driver

Alternatively FZX fonts can be used as the console output, to enable them compile with the flag:

    -pragma-need=fzxterminal

The font can be configured with the following pragma:

    -pragma-redirect:CRT_FONT_FZX=_ff..

Where the font name is the same as defined by newlib.

Scrolling is handled by the screen routine in ROM3 once more.

### The VT/ANSI console driver

The ANSI driver provides a VT100 emulation, accepting escape codes that are compatible across the platforms that support the ANSI driver and of course unix terminals. It can be enabled by supply the option `-clib=ansi` to your compilation line.

The conio.h variant provided by z88dk is tightly interconnected to this driver and provides useful extra features like cursor positioning and detection of the current txt resolution.

The number of columns used by the ansi driver can be configured at compile time using the option `-pragma-define:ansicolumns=XX`, where XX is one the following values:

     24, 28, 32, 36, 40, 42, 51, 64, 80, 85, 128, ROM24, ROM28, ROM32 and ROM36.

For example, the following command will compile the ansitest program with 64 columns:

    zcc +zx ansitest.c -create-app -lndos -clib=ansi -pragma-define:ansicolumns=64

You can switch to using the ROM font by specifying the following options to the compile line:

    -pragma-define:ansifont=15616 -pragma-define:ansifont_is_packed=0

## Math Libraries

The ROM calculator is supported by use of the `-lmzx` library (also selected via the target’s native math flags in `zx.cfg`: `Z88MATHLIB mzx`). A more compact version is available with `-lmzx_tiny`; that version lacks conversion to/from `long` and parsing of scientific notation.

ZX ROM maths libraries use lower precision than genmath (`-lm`) and math48 (`-lmath48`) and are typically slower; they save memory. For IEEE single (**math32**, full main library) and half-float (**math16**, adjunct — pair with a full lib for stdio) see [Classic Maths Libraries](Classic--Maths-Libraries) (`--math32`, `--math16`, …).

## Generic File I/O

You can choose to link with a single library that implements file I/O functionality, such as fopen, fread, etc. 

### Spectrum +3 and Residos Support

For plus3dos support use:

    zcc +zx -lp3 file.c

or for Residos support define RESIDOS as well:

    zcc +zx -DRESIDOS -lp3 file.c

### Esxdos Support

Link the esxdos library for real esxDOS file I/O (overrides the default ndos stubs):

    zcc +zx -lesxdos file.c

### Microdrive Support

Example: [Microdrive status](mdvtest)

The Interface 1 is supported by both a low-level library that talks to the hardware directly and also the [generic basic driver](Platform-ZX-Basic-Driver). To use the low-level library, add -lzxmdv to the command line, like so:

    zcc +zx -lzxmdv -DAMALLOC file.c 

The zxmdv.lib library is particularly powerful as it permits true random file access and the number of files that can potentially be opened simultaneously is limited only by the cartridge's capacity and the available system memory. However, by default z88dk limits the number of open files to 10, see 'FOPEN_MAX' in `stdio.h`. To achieve all this the malloc() function is used internally, but the rename() function does not need any dynamically allocated memory.

The files created with the **open** function are of the "PRINT" type, which means you can also use them with the BASIC OPEN command.

### rs232
The serial interface is currently selected at linking time, the following library files are available:

rs232plus.lib - 
  ZX Spectrum Plus

rs232if1.lib - 
  ZX Interface 1

rs232morex.lib - (untested) 
  Morex Peripherals, B&V Interface, Indescomp

### ZX Basic I/O

To support the many other disc systems that are available for the Spectrum, a [generic basic driver](Platform-ZX-Basic-Driver) can also be linked in. To adapt this library for the target disc system a BASIC program will need to be written.

## Interaction with ZX Basic and Add-On Hardware 

### General Support ([`<arch/zx/spectrum.h>`](zxbasic.md))

Provides functionality to interact with ZX Basic as well as to detect or interact with add-on hardware devices. This includes Kempston and AMX mice. 

However, some more complex add-on devices have their own separate header files (see the sections below)

Full details of this header are at [arch/zx/spectrum.h](LIBRARY-ZX-Spectrum-%28arch-zx-spectrum.h%29)

### Interface 1 Support (`<zxinterface1.h>`)

Provides functionality to interact with the capabilities of the Interface 1.

Full details of this header are at [zxinterface1.h](LIBRARY-ZX-Interface-1-%28zxinterface1.h%29)

### Opus Discovery Support (`<zxopus.h>`)

Provides functionality to interact with the capabilities of the Opus discovery.

Full details of this header are at [zxopus.h](LIBRARY-ZX-Opus-Discovery-%28zxopus.h%29)

### Currah uSpeech Support (`<zxcurrah.h>`)

Provides functionality to interact with the Currah uSpeech.
  
Full details of this header are at [zxcurrah.h](LIBRARY-ZX-Currah-uSpeech-%28zxcurrah.h%29)

### Low resolution (32x48 or 64x48) Graphics (`<zxlowgfx.h>`)

Provides low resolution (32x48 or 64x48) colour graphics capabilities in the header [zxlowgfx.h](LIBRARY-ZX-Low-Res-Colour-Graphics-%28zxlowgfx.h%29).
  
Unfortunately, this feature is implemented directly in the header file rather than as a linkable library.

### SP1 Software Sprites (`<sprites/sp1.h>`)

Provides facilities to use software sprites while using the classic library.
  
Full details of this header are at [sp1.h](LIBRARY-SP1-Software-Sprites-%28sp1.h%29)

# 'appmake' Tool Extras

The appmake tool can be run in “dumb” mode to generate the corresponding audio track of some external program. 

In example:

	z88dk-appmake +zx -b cassette.tap --audio --fast --dumb

Builds the audio track for the given '.tap' file.
The optional ”fast” flag will produce a non-standard audio track which, even if faster, should be still loadable by the real computer. 

An advanced feature can glue together binary blocks to get a ready made package; in example:

	z88dk-appmake +zx -b program.bin --org 32752 --screen screen.scr --fast --extreme -o program.tap

The screen can be passed in 'tap' or 'tzx' format too.

# Related wiki

* [Getting started](Getting-Started)
* [Tool — zcc](Tool---zcc) · [Tool — appmake](Tool---appmake)
* [Spectrum Next](Platform---Sinclair-ZX-Spectrum-Next) (`+zxn`)
* [Timex TS2068](Platform---Timex-TS2068)
* Newlib Spectrum guide in-tree: [`doc/ZXSpectrumZSDCCnewlib_GettingStartedGuide.md`](https://github.com/z88dk/z88dk/blob/master/doc/ZXSpectrumZSDCCnewlib_GettingStartedGuide.md)
* Spectrum tutorials: [`doc/target/zx/`](https://github.com/z88dk/z88dk/tree/master/doc/target/zx)

# Links

[Death Star game, ZX Interface 2 ROM version](http://www.fruitcake.plus.com/Sinclair/Interface2/Cartridges/Interface2_RC_New_3rdParty_DeathStar.htm)

[Black Star game, a Space Invaders clone + sources](https://www.usebox.net/jjm/blackstar/)

[Introducción a Z88DK (Spanish)](http://wiki.speccy.org/cursos/z88dk/contenidos)

[ZXVGS](http://zxvgs.yarek.com/en-index.html) is an operating system for ZX Spectrum compatible computers.
