# Hardware summary

* Z80 @ 3.5469 MHz
* 64k RAM, plus 16k video RAM (32k with the optional expansion) that is paged in over the main RAM when it is used
* GDG video: 320x200 in 4 colours (planes I and II) from a programmable palette of 16, 640x200 in 2 or 4 colours, and the MZ-700 text screen
* SN76489 sound chip
* MB8876 floppy controller (MZ-1E05 disc interface or the MZ-800's own), 3.5" 2DD discs
* 2 joystick ports

The `+mz800` target is for the machine running in MZ-800 mode, booted from a disc. The older [`+mz`](Platform---Sharp-MZ) target still builds tape programs that run in MZ-700 mode.

# Classic library support (`+mz800`)

* [ ] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics
* [x] PSG sound
    * [ ] ETracker (SAA tracker)
    * [x] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [ ] File I/O (sector level disc access only: `mz800_disk_rw`)
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

# Quick start

    zcc +mz800 -create-app program.c

`program.d88` is a boot disc image: 2DD, 2 sides, 80 cylinders, 16 sectors of 256 bytes. Put it in the first drive and reset the machine **in MZ-800 mode** (not MZ-700 mode): the IPL ROM loads the program, printing its name (in capitals) while it does, and runs it. No BASIC or other disc is needed.

The IPL reads the program to `$1200` and moves it to its load address. The program, with its initialised data, can be up to 48k (`$1200` to `$CEE8`); appmake checks. Options of `appmake +mz800`:

| Option | Meaning |
|--------|---------|
| `-b`, `--binfile` | The linked binary |
| `-o`, `--output` | Name of the .d88 file |
| `--org` | Load address (default: found from the crt0 map) |
| `--exec` | Execution address (default: the load address) |
| `--blockname` | The name the IPL prints, up to 12 characters (made upper case: the IPL prints Sharp ASCII) |

# Memory

| Address | Contents |
|---------|----------|
| `$0000-$0FFF` | RAM (the crt maps the IPL ROM out) |
| `$1000-$1FFF` | Unused: the character generator is paged in here whenever the video RAM is |
| `$2000-` | The program (`CRT_ORG_CODE`, default `$2000`) and its data |
| `$8000-$9FFF` | The video RAM window, only while a library routine is drawing |
| `$E000-$FFFF` | RAM; the stack is at the top of memory |

The video RAM sits over `$8000-$9FFF` (and the character generator over `$1000-$1FFF`) only while one of the library's drawing routines runs: `plot`, `printf` and the rest page it in, draw, and page it out again with interrupts off. This means:

* the drawing routines are linked first (section `code_driver`) and must stay below `$8000`: they do, and a program of up to 24k never notices;
* a program's own code and data may be anywhere else, including `$8000-$9FFF`, but must not be in `$1000-$1FFF`;
* the stack must not be in those ranges: the crt puts it at the top of memory (the IPL's own stack is inside `$1000-$1FFF`).

# Generic console

The generic console is the default and is 40x25 characters on the 320x200 screen, drawn in the 4 pens (the same pens as the graphics).

* `textcolor()` and `textbackground()` set the ink and paper pens. conio's 16 colours are mapped to the nearest of the 4 pens; `-pragma-define:CLIB_CONIO_NATIVE_COLOUR=1` takes the colour as the pen number (0-3) instead.
* The default palette is black, bright red, bright green and white. Change it with `mz800_set_palette()`.
* Inverse, bold and underline are the VT52 codes of the generic console: `ESC p` / `ESC q` (inverse on/off), `ESC 2` / `ESC 3` (bold) and `ESC 0` / `ESC 1` (underline).
* `console_ioctl(IOCTL_GENCON_SET_FONT32, ...)` and `IOCTL_GENCON_SET_UDGS` set the font and the UDGs.

The font in ROM is not used (it is the Sharp character generator, whose codes are not ASCII): the default is the same 8x8 font as the other classic targets.

# Graphics

`plot()`, `unplot()`, `xorplot()`, `point()`, `clg()`, `getmaxx()` and `getmaxy()` work on the 320x200 screen, and the rest of the wide graphics library (`draw()`, `drawb()`, `circle()` ...) is built on them.

The colour is the console's: `plot()` draws in the ink pen and `unplot()` in the paper pen set by `textcolor()` and `textbackground()` (or by `mz800_gfx_ink(ink, paper)`), pens 0-3. `xorplot()` flips a pixel between the ink and the paper, and `point()` is 1 for a pixel that is not pen 0.

    #include <graphics.h>
    #include <conio.h>
    #include <arch/mz800.h>

    clg();
    mz800_set_palette(2, 9);        /* pen 2 is bright blue (colours are IGRB: 1 blue, 2 red, 4 green, 8 bright) */
    mz800_gfx_ink(2, 0);            /* draw in pen 2 on pen 0 */
    plot(10, 10);
    drawb(20, 20, 100, 50);

# Keyboard

`getk()` and `fgetc_cons()` return ASCII; the `in_Inkey()`, `in_KeyPressed()` and `in_LookupKey()` of `<input.h>` read the matrix directly, with SHIFT and CTRL tables. The keyboard matrix has the legends of the real machine: letters are lower case (upper with SHIFT), CTRL gives 1 to 26, the cursor keys are 11 (up), 10 (down), 8 (left) and 9 (right), RETURN is 13, DEL is 12 (127 with SHIFT) and F1-F5 are 128-132.

The machine has no ESC key. BREAK returns 12 (delete, as the library's `CRT_KEY_DEL` is 12 and an emulator's Backspace key is the BREAK key), and SHIFT+BREAK returns 27.

The modifiers' scan codes for `in_KeyPressed()` are `IN_KEY_SCANCODE_SHIFT`, `IN_KEY_SCANCODE_CTRL` and `IN_KEY_SCANCODE_BREAK`.

# Joystick

`joystick(n)` of `<games.h>`:

| n | Device |
|---|--------|
| 1, 2 | The hardware joystick ports (read at `$F0` and `$F1`) |
| 3 | QAOP and space |
| 4 | The keypad (the MZ-800 has none: reads nothing) |
| 5 | hjkl, s and d |
| 6 | The cursor keys and space |

# Sound

The SN76489 is at port `$F2`, and the library's SN76489 [PSG library](Classic---PSG-Library) (`PSGPlay()`, `PSGFrame()`, the sound effect calls) is part of the target library: include `<psg/PSGlib.h>` and call `PSGFrame()` once a frame (poll the vertical blank with `mz800_wait_vblank()`). The chip is clocked at the CPU's 3.5469 MHz.

# Disc access

`<arch/mz800.h>` has a sector level driver for the MB8876. There is no file system: the boot disc is the program followed by whatever space you use.

    int mz800_disk_rw(uint8_t write, uint8_t drive, uint16_t sector, void *buf);
    void mz800_disk_off(void);

`sector` is the IPL's logical sector number: track = sector / 16, cylinder = track / 2, side = track & 1, sector ID = sector % 16 + 1. Sector 0 is the IPL header, the program starts at sector 1 and runs for `(size + 255) / 256` sectors; everything after that is free. It returns 0, or the controller's error bits. Interrupts must be off. The drive's motor is left running until `mz800_disk_off()`.

Two things to know about the hardware:

* The controller's bus is inverted. The driver takes care of it, so the data you read and write is the data on the disc as the program sees it; the disc image holds it complemented.
* Reading or writing single sectors one after another is slow: the next sector has usually just gone by (200 ms a turn). Use every other sector of a track (IDs 1, 3, 5 ...) for data that is moved a sector at a time.

# `<arch/mz800.h>`

| Function | Meaning |
|----------|---------|
| `mz800_gfx_init()` | 320x200, 4 pens, the default palette, video RAM out of the map |
| `mz800_gfx_ink(ink, paper)` | The pens `plot`, `unplot`, `xorplot`, `clg` and the console use |
| `mz800_set_palette(pen, colour)` | Pen 0-3 is colour 0-15 (IGRB: 1 blue, 2 red, 4 green, 8 bright) |
| `mz800_set_mode(mode)` | The display mode (`$CE`): 0 = 320x200 4 colours, 4/5 = 640x200 2 colours, 6 = 640x200 4 colours, 8 = MZ-700 text |
| `mz800_wait_vblank()` | Wait for the start of the vertical blank |
| `mz800_disk_rw(write, drive, sector, buf)` | Read or write a 256 byte sector |
| `mz800_disk_off()` | Stop the drive's motor |

# Limitations

* Only the 4 pen 320x200 screen has console and graphics support (the 640x200 and 16 colour modes can be set with `mz800_set_mode()` but nothing draws in them), and there are no text modes.
* No interrupts or file I/O in the library: the keyboard and the vertical blank are polled.
* Tested only on emulators (see below) and on a model of the machine in z88dk-ticks (`lib/ticks/memory/mz800.lua`) that runs the real IPL ROM. The joystick ports, the SN76489's pitch and the disc timing are unverified on real hardware.

# Emulators

* [Takeda's EmuZ-800](http://takeda-toshiya.my.coocan.jp) - tested. It boots the `.d88` from the first floppy drive (reset in MZ-800 mode) and runs graphics, keyboard, sound and disc writes. It needs the MZ-800 ROMs split into the files it expects: `MZ700IPL.ROM` (4k), `MZ800IPL.ROM` (**exactly 6k or 8k**: other sizes are silently ignored and the screen stays blank) and `FONT.ROM` (4k). It does not read the joystick ports. After rebuilding a disc, make sure the emulator has reloaded the image: it keeps the old one.
* [MAME](https://www.mamedev.org) `mz800` - not usable: the driver does not draw the 320x200 modes and has no floppy drive that takes these images (it has cassette and quick disk only).

# Links

* [Sharp MZ (Wikipedia)](https://en.wikipedia.org/wiki/Sharp_MZ)
* [Sharp MZ (80,700,800,1500) with the `+mz` target](Platform---Sharp-MZ) - tape programs in MZ-700 mode
