<!-- draft:verified -->

![](images/platform/cpm.jpg)

# Platform — CP/M (`+cpm`)

Config: **`lib/config/cpm.cfg`**. One target, **two library worlds**. Confirm with `zcc +cpm -h`.

## Classic vs newlib (do not confuse)

| | **Classic CP/M** | **Newlib CP/M** |
|--|------------------|-----------------|
| Select | Default: omit `-clib` or use classic names below | **`-clib=new`**, **`sdcc_ix`**, or **`sdcc_iy`** |
| **Not** | — | **Not** `-subtype=new` (old wiki text was wrong; subtypes are disc/machine packaging) |
| Headers | `include/` | `include/_DEVELOPMENT/common/` |
| CRT | Classic `lib/target/cpm/classic/cpm_crt0` | Newlib m4: `libsrc/target/cpm/cpm_crt.asm.m4` |
| Link lib | e.g. `-lcpm_clib`, `-lcpm8085_clib`, … | `-lcpm` (newlib product) + sdcc/sccz80 clibs |
| File I/O | Classic FCB / fcntl in classic library | Newlib FCB host I/O + optional FatFs stack |
| Examples | `examples/` | `libsrc/_DEVELOPMENT/EXAMPLES` |

**Subtypes** are mostly **disc image / machine packaging** (`-Cz+cpmdisk` / `.com`). They apply to both worlds unless a subtype forces a classic `-clib=` (for example some 8080 machines). Always read the subtype line in `cpm.cfg`.

---

## Reference card — classic (`lib/config/cpm.cfg`)

| Item | From `cpm.cfg` |
|------|----------------|
| **Target** | `+cpm` |
| **OPTIONS defaults** | `-clib=default -subtype=default`; defines `__CPM` |
| **Classic CRT0** | `lib/target/cpm/classic/cpm_crt0` |
| **Classic CLIB** | `default` → `-lcpm_clib` (Z80); `ixiy`; `z180`; `8080`; `8085`; `ansi` / `ansi40` |
| **Optional size** | Often `-lndos` when you do not need file FCBs (not on the default CLIB line) |
| **Default subtype** | `default` → `-Cz+newext -Cz-e -Cz.com` (`.com` style) |
| **Machine subtypes** | **Many** (~100+) via `-Cz+cpmdisk -Cz-f -Cz<format> …` — kaypro, cpc, trs80, pcw, adam, … Full list: **`zcc +cpm -h`** and **`z88dk-appmake +cpmdisk -h`** |
| **Subtype may force CPU/clib** | Examples in cfg: `alphatp2` / `corvette` → `-clib=8080`; `bondwell2` → `-clib=ixiy`; `mikko320` → `-clib=8085` |
| **Tree** | `libsrc/target/cpm/` (classic + newlib CRT live under this target tree) |

### Classic subtype groups (summary only)

| Group | Role |
|-------|------|
| `none` | No appmake packaging |
| `default` | Produce `.com` (newext) |
| `*disk` machine names | CP/M disc image for emulators / real hardware (`+cpmdisk`) |
| Special | e.g. `bbctorch` uses `+bbc`; some force graphics pragmas / extra `-l` |

Do **not** paste the entire subtype list into docs; it grows with releases. The cfg and `zcc +cpm -h` are authoritative.

---

## Reference card — newlib (`lib/config/cpm.cfg`)

| Item | From `cpm.cfg` |
|------|----------------|
| **Select** | `-clib=new` (sccz80), `-clib=sdcc_ix`, `-clib=sdcc_iy` |
| **CRT** | `libsrc/target/cpm/cpm_crt.asm.m4` |
| **Link** | `-lcpm` + `lib/clibs/sccz80` or `lib/clibs/sdcc_ix` (**both** sdcc models use `sdcc_ix` lib dir) |
| **Includes** | `-isystem …/include/_DEVELOPMENT/common` |
| **Subtypes** | Same packaging names as classic (`.com` / `+cpmdisk`). Prefer a plain `default` / explicit disc format; do not use a classic-only forced `-clib=8080` subtype unless you intend that CPU |
| **File I/O** | Unprefixed `open`/`read`/`write` (FCB) on suitable builds; FatFs via [z88dk-lib](Tool---z88dk-lib) — [Newlib File I/O and FatFs](Newlib_File_IO_and_FatFs) |

```text
zcc +cpm -clib=new -vn hi.c -o hi
zcc +cpm -clib=sdcc_iy -vn hi.c -o hi
zcc +cpm -clib=sdcc_iy -subtype=default -create-app -o hi hi.c
```

---

## Verified CPU / maths variants (changelog / smoke)

| Recipe | Result on this tree |
|--------|---------------------|
| `zcc +cpm -clib=8085` | **OK** (classic 8085 CP/M) |
| `zcc +cpm -clib=z180` | **OK** |
| `zcc +cpm -clib=z180 -lm` | **OK** links `math32_z180` (v2.5). `--math48` links `math48_z180` |
| `zcc +cpm -clib=8085 -lm` | **OK** links `math32_8085` (v2.5). `--math-mbf32` links `mbf32_8085` |
| `zcc +cpm -clib=8080 -lm` | **OK** links `math32_8080` (v2.5). `--math-mbf32` links `mbf32_8080` |
| `zcc +cpm -clib=8085 --math16` | **OK** links `math16_8085` (v2.5) |
| `zcc +cpm -clib=sdcc_iy` | **OK** (newlib) |
| Far heap | Documented for **Amstrad PCW** subtypes (`pcw40` / `pcw80` in cfg) — v2.4 |
| Disc images | Large `-subtype=` list via appmake `+cpmdisk` (v2.1–v2.4 expansions). Run `zcc +cpm -h` for the full list on your install |

## Classic library support (`+cpm`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [x] Far heap (Amstrad PCW only)
* [ ] Interrupts
* [ ] RS232

z88dk provides extra libraries for many CP/M machines that support accessing functionality
such as sound, graphics etc

Newlib on CP/M is selected with **`-clib=new`** (sccz80), **`-clib=sdcc_ix`**, or **`-clib=sdcc_iy`** — **not** with `-subtype=…` (subtypes choose disc/machine packaging). See the [newlib reference card](#reference-card--newlib-libconfigcpmcfg) above.

The CP/M platform is a surprisingly useful port when used in combination with [ZXCC](https://www.seasip.info/Unix/Zxcc/), the two together can easily test whether an algorithm works, or whether there's an issue in the compiled output code.

ZXCC is trivial to extend, and you can easily permit access to serial ports, host system calls, advanced paging techniques etc testing out many areas of your code.

##  Quick Start 
	
	zcc +cpm -lm -lndos -o adventure.com adv_a.c

	zcc +cpm -lm -o ddir.com ddir.c

The ndos.lib library is useful to save memory when file support is not necessary. 

Without specifying a `-o` option, a file called `a.com` is produced, this can be run with `zxcc` as follows:

	zxcc a.com

By default, z88dk will generate code suitable for running on a z80 based machine, to compile for an 8080 machine add the option `-clib=8080`:

	zcc +cpm -clib=8080 -lm -lndos -o adventure.com adv_a.c

Alternatively for an 8085 machine:

	zcc +cpm -clib=8085 -lm -lndos -o adventure.com adv_a.c

On `-clib=8080` and `-clib=8085`, `-lm` links `math32_8080` / `math32_8085`. Those CPUs had no default float library before v2.5. `--math-mbf32` selects `mbf32_8080` / `mbf32_8085`. Try it when size or speed matters more than the IEEE format.

## Creating a disc

appmake supports creating a number of CP/M disc formats that can be used directly by emulators or easily converted using 3rd party tools. Many of these can be produced as part of the compilation step using the `-subtype=XXXX -create-app` options.

To create a disc image with a binary, you can use the following command:

     z88dk-appmake +cpmdisk -f [format] -b [binary file]

The file will be created on disc with a .COM extension.

The supported formats are displayed by specifying the `-h` option:

     z88dk-appmake +cpmdisk -h

## Library Support

Besides the standard library routines, the **''bdos(int func,int arg)''** and the the **''bios(int func,int arg,int arg2)''** function calls allows direct access to the bios of the system.

## Generic console

A hardware agnostic generic console that maps into ADM-3A control codes is available. This permits portability of `<conio.h>` code across CP/M targets that do not have a specific implementation. To use it add the following command line parameters:

    --generic-console -pragma-define:CONSOLE_COLUMNS=X -pragma-define:CONSOLE_ROWS=Y

Where X and Y are replaced with the size of the screen. The maximum supported screen size is 80x25.

## File access

The classic CP/M target supports file access and distinguishes between text and binary files. A sector cache is implemented within the fcntl functions to speed up byte-orientated read and write operations.

The default configuration provides space for 3 FCBs, to configure more use the pragma: `-pragma-define:CLIB_OPEN_MAX=nn`

'stdin' and 'stdout' redirection is also supported at startup, by passing the "<filein" or ">fileout" command arguments. This will have an impact on FCB usage.
If not

A fixed program name for argv[0] can be set with the following #pragma directive:
    #pragma string name <application name>

## Optimization

There are a couple of #pragma commands which might be used to cut down the size of the resultant executable:

* `-pragma-define:CRT_ENABLE_COMMANDLINE=0` - Disable command line argument parsing
* `-pragma-define:CRT_COMMANDLINE_REDIRECTION=0` - Disable command line argument redirection ('<', '>')
* `-pragma-define:CRT_OPEN_MAX=0` - Disable file support, you will link with `-lndos`
* `#pragma output noprotectmsdos` - strip the [MS-DOS protection header](Platform---CPM#program_boot_protection)

## Relocating programs

z88dk provides a couple of experimental options to help in relocating a program interactig with the CP/M system.

### Relocating programs for a CP/M system with a different base address (a.k.a. ALTCPM)

All the official commercial systems with a different base address had the base address shifted at 4200h.  The known ones were the TRS80 Model 1, Heath Zenith H8/H89, Triumph Adler P2, Sharp PC-3200.  All of them were later improved with a hardware memory mapper to shuffle the RAM pages and a new CP/M version supporting the standard CP/M memory addresses.

A recent implementation for the ZX Spectrum with BetaDisk and 640K floppy drives sets the base address at 6000h.

To relocate the programs for such systems add "-zorg=0x4300" or "-zorg=0x6100".

### Putting programs in ROM or in a non-volatile RAM position

Using the "-zorg" parameter shift also the pointers to the CP/M system.
In case of a relocated program also the desired CP/M base address needs to be manually specified, e.g.:
    -zorg=0xc000 -pragma-define:CPM_BASE_ADDRESS=0x0000

## Hardware specific extensions

Some hardware specific functions have been adapted to run on both native platorm and generic CP/M environment (the 'gfx' prefix is used for library modules including graphics extensions only).

* `-subtype=actrix` (Actrix disk image format)
* `-subtype=alphatro` ([Alphatronic PC](Platform---Alphatronic-PC))
* `-subtype=alphatp2 -clib=8085` ([Triump Adler P2](Platform---Alphatronic-P2))
* `-subtype=altos5` (Altos 5 disk image format)
* `-subtype=altos580` (Altos 580 disk image format)
* `-subtype=apple2` ([Apple II Z80 Softcard](Platform---Apple-2))
* `-subtype=aussie` ([Aussie Byte](Platform---Aussie))
* **-lcpccpm** ([Amstrad CPC](Platform---Amstrad-CPC)), e.g. Amstrad CPC464 SS
* **-lc128cpm**, **-lgfx128**, **-lgfx128hr**, **-lgfx128hr480** ([Commodore 128](Platform---Commodore-128))
* `-subtype=pcw40` ([Amstrad PCW 8256](Platform---Amstrad-PCW))
* `-subtype=pcw80` ([Amstrad PCW 9512](Platform---Amstrad-PCW))
* `-subtype=bbc` ([BBC Micro, Acorn Z80 expansion](Platform---BBC-Micro))
* `-subtype=bbctorch` ([BBC Micro, Torch Z80 expansion with ZPN ROM](Platform---BBC-Micro))
* `-subtype=bondwell` ([Bondwell 12/14](Platform---Bondwell))
* `-subtype=bondwell2` ([Bondwell 2](Platform---Bondwell2))
* `-subtype=einstein` ([Tatung Einstein](Platform---Tatung-Einstein))
* `-subtype=px4` ([Epson PX4 (HC-40)](Platform---Epson-PX4))
* `-subtype=px8` ([Epson PX8 (HC-80)](Platform---Epson-px8))
* `-subtype=gemini` ([Gemini Galaxy](Platform---Gemini))
* `-subtype=itt3030' ([ITT 3030](Platform---ITT-3030))
* `-subtype=microbee` ([MicroBEE](Platform---Microbee))
* **-lnewbrain_cpm** ([Grundy NewBrain](Platform---Grundy-Newbrain))
* `-subtype=dmv` (NCR DecisionMate disk image format)
* `-subtype=televideo` (Televideo TS-80x disk format) 
* `-subtype=tiki100` ([Tiki-100 (formerly Kon-Tiki)](Platform---Tiki100))
* **-ltrs80_cpm**, **-lgfxtrs80**, **-lgfxtrs80m2**, **-lgfxeg2000**, **-lgrafyx4**, **-lgrafyx4_3**  ([TRS-80 and clones](Platform---TRS80))
* `-subtype=omikron` ([TRS-80 Model I](Platform---TRS80)) Omikron CP/M disk image
* `-subtype=lifeboat`, **-lgfxtrs80m2** ([TRS-80 Model II](Platform---TRS80)) LifeBoat or ATON CP/M disk image
* `-subtype=ptcpm`, **-lgfxtrs80m2** ([TRS-80 Model II](Platform---TRS80)) Pickles & Trout CP/M or CP/M Plus disk image
* `-subtype=fmgcpm`, **-lgfxtrs80m2** ([TRS-80 Model II](Platform---TRS80)) FMG CP/M disk image
* `-subtype=holmes`, ([TRS-80](Platform---TRS80)) Holmes VID-80 upgrade CP/M disk image
* `-subtype=merchant`, ([TRS-80 Model III](Platform---TRS80)) Memory Merchant CP/M disk image
* `-subtype=montezuma` ([TRS-80 Model 4](Platform---TRS80)) Montezuma CP/M disk image
* `-subtype=lnw80` (LNW-80, a [TRS80](Platform---TRS80) clone)
* `-subtype=zxplus3` ([Sinclair ZX Spectrum](Platform---Sinclair-ZX-Spectrum))
* **-lgfxzcn** ([Amstrad NC-100/NC-200](Platform---Amstrad-NC)) 480x64 graphics on ZCN
* `-subtype=hp125` (HP-125/HP-120) 
* `-subtype=kaypro83` ([Kaypro 83](Platform---Kaypro)) 
* `-subtype=kaypro84` ([Kaypro 84](Platform---Kaypro))
* `-subtype=attache` ([Otrona Attachè](Platform---Otrona) 320x240 graphics)
* `-subtype=adam` ([Colecovision Adam](Platform--Colecovision-Adam) 256x192 graphics)
* `-subtype=nascom` ([Nascom](Platform---Nascom))
* `-subtype=excali64` ([BGR Excalibur 64](Platform---Excalibur64))
* `-subtype=rc700` ([Regnecentralen RC700](Platform-Regnecentralen-RC700))
* (untested) **-lgfxep**, **-lgfxephr** ([Enterprise 64 / 128](Platform---Enterprise64))
* (untested) **-lgfx9001**, **-lgfx9001krt** ([Robotron Z9001, KC85/1, KC87](Platform---Robotron-Z9001))
* `-subtype=svi` ([Spectravideo SVI](Platform---Spectravideo))
* `-subtype=qc10` (Epson QX-10/QC-10)
* `-subtype=kayproii` ([Kaypro II](Platform---Kaypro))
* `-subtype=lynx` ([Camputers Lynx](Platform---Camputers-Lynx))
* `-subtype=md2` (Morrow MicroDecision 2)
* `-subtype=md3` (Morrow MicroDecision 3)
* `-subtype=mbc200` ([Sanyo MBC-200/225/1200/1250](Platform---Sanyo))
* `-subtype=mbc1100` (Sanyo MBC-1000/1100/1150, or MBC-1250 on drive F:)
* `-subtype=mbc1160` (Sanyo MBC-1160 or MBC-200/1200/1250 with no extra lib)
* `-subtype=mbc2000` (Sanyo MBC-2000)
* `-subtype=mz2500` ([Sharp MZ2500](Platform---Sharp-MZ2500))
* `-subtype=northstar` (Northstar Horizon & Northstar Advantage), double density format
* `-subtype=northstards` (Northstar Horizon & Northstar Advantage), double side and double density format
* `-subtype=northstarsd` (Northstar Horizon & Northstar Advantage), single density format
* **-lnorthstar** ([NorthStar Advantage](Platform---Northstar)) 640x240 graphics. The NorthStar product also links the classic games library (`joystick()`).
* `-subtype=osborne1` (Osborne 1 & Osborne Executive)
* `-subtype=osborne1sd` (Osborne 1), single density format
* `-subtype=smc777` ([Sony SMC-70/SMC-777](Platform---SMC-777))
* `-subtype=pasopia` ([Toshiba Pasopia](Platform---Toshiba-Pasopia7))
* `-subtype=msx` (MSX for use with MSXDOS, the [MSX](Platform---MSX) specific target is generally preferrable)
* `-subtype=bic` (A5105/BIC)
* `-subtype=nabu`, `-subtype=nabubdos` ([NabuPC](Platform---Nabu))
* `-subtype=rm380z` ([Research Machines RM-380Z](Platform---RM-380Z))
* `-subtype=tim011` ([TIM-011](Platform---TIM011))
* `-subtype=v1050` ([Visual Technology - Visual 1050](Platform---Visual-1050))
* `-subtype=vt180` (DEC VT-180 disk image format)
* `-subtype=x1` ([Sharp X1](Platform---Sharp-X1))
* `-subtype=bigboard` ([Xerox 820 / Ferguson BigBoard](Platform---Xerox-820), 8" 77trk disk image format)
* `-subtype=x820` ([Xerox 820 / Ferguson BigBoard](Platform---Xerox-820), 5" 40trk disk image format)
* `-subtype=h8d` Heath/Zenith Z89, H17 disk unit H77/Z-77 or H87/Z-87 SSSD drives, 100K
* `-subtype=hz89` as above, no disk container specified (useful with a hard-sector container like -Cz--container=h17)
* `-subtype=hz89b` as above, no interleave (normally used with a container like -Cz--container=imd)
* `-subtype=hz89s` Heath/Zenith Z89, soft sectored 200K disk images (IMD)
* `-subtype=magnolia` Heath/Zenith H89/Z89/Z90 SSDD (Magnolia 180K disk unit)
* `-subtype=hz100` Heath/Zenith Z100
* `-subtype=z80pack` Z80pack emulator floppy format

Additionally, the following options support the following S100 video cards which were
common additions to early 8080 machines such as the Altair 8800, IMSAI.

* `--vti -pragma-export:VTI_DISPLAY=0xc000` Support for display on the VTI graphics card. Change VTI_DISPLAY to the address configured with the hardware dip switches.
* `--vio` Support for generic console and lores graphics on the VIO graphics card.
* `--vdm` Support for generic console and very lores graphics on the Altair 8800 VDM-1 graphics card.

## Program boot protection

The code generated for CP/M based computers is protecting by default the MS-DOS environment.

In a similar way we can extend the protection to the 8080 based systems (which could crash if compiled for the Z80).

Just add to your source program:

    #pragma output protect8080

## Disk image tricks
The 'samdisk' tool by Andrew Owen provides powerful features to convert between the disk images or edit them.

A very useful option permits to copy the boot tracks from a valid system disk and overwrite the approximation introduced by appmake.

In example, supposing we created a disk image for LNW-80, we can borrow the 3 boot sectors from another disk image:

    samdisk --cyls=3 --merge lnw80.imd a.imd

## CP/M related Links

* http://www.seasip.info/Cpm/index.html
* http://zxvgs.yarek.com/en-index.html   (ZXVGS is also natively supported)
* https://techtinkering.com/articles/tag/cpm/
