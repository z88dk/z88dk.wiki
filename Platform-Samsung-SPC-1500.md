# Hardware summary

* Z80 @ 4 MHz
* 64k RAM, and a 32k IPL ROM or a 32k Hangul BASIC ROM that can be paged over the lower half of it for reads
* MC6845 CRT controller and the Sharp X1's style of video: three bit planes (blue, red and green) of 16k, 320x200 (40 column mode) or 640x200 (80 column mode) in 8 colours from a programmable palette, with a text layer of attributes and character codes over it
* AY-3-8910 sound chip; port A of the chip is the joystick port and port B drives the cassette deck's motor relay
* 8255 PPI: the cassette (in and out), the vertical blank bit, the printer and the 40 or 80 column and double access bits
* A keyboard matrix read through I/O ports, a built in cassette deck, a joystick port (MSX style) and an optional external 5.25" floppy drive

The video memory is not in the Z80's memory map: the planes are behind I/O ports (`OUT (C),A` and `IN A,(C)` with the whole of `BC` the address) at `$4000` (blue), `$8000` (red) and `$C000` (green).

The `+spc1500` target builds a cassette that is loaded by the IPL's "C: cassette system" and takes over the whole machine.

# Classic library support (`+spc1500`)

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
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [ ] File I/O (cassette files only: `spc1500_tape_save` and `spc1500_tape_load_to`)
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

The AY players (Arkos2, WYZ, Vortex) are built into the library and use `set_psg()`, but have not been tried.

# Quick start

    zcc +spc1500 -create-app program.c

`program.tap` is a cassette image in the format [MAME](https://www.mamedev.org) reads: one byte, `0` or `1`, for each bit of the tape. Add `--wav` to the appmake options (`-Cz--wav`) for a `.wav` file as well, for a real machine's cassette input.

To run it:

1. Reset the machine: the IPL shows a menu of `F` (floppy system), `R` (ROM BASIC) and `C` (cassette system).
2. Press `C`. The IPL says it is looking for a program from CMT and to push the play button.
3. Start the tape. The IPL finds the program (it prints its name), loads it and runs it.

A program takes about 15 seconds of leader and about 7 ms for each byte of its packed size to load: a 27k packed program takes about 3.5 minutes.

The tape holds three blocks in the machine's own format: a header, a 128 byte bootstrap (the IPL loads exactly that much, at `$0000`, and runs it) and the program packed with ZX0. The bootstrap moves itself to `$F000`, loads the packed program with the IPL ROM's own tape loader so that it ends at `$EFE0`, selects RAM, unpacks the program to `$0000` and starts it. Options of `appmake +spc1500`:

| Option | Meaning |
|--------|---------|
| `-b`, `--binfile` | The linked binary |
| `-c`, `--crt0file` | The crt0 file used in linking (for its map) |
| `-o`, `--output` | Name of the .tap file |
| `--name` | The name the IPL prints, up to 14 characters (default: the name of the binary, in capitals) |
| `--wav` | Also write a .wav file (44.1 kHz, 8 bit, mono) |

# Memory

The program is linked at `$0000` and has the whole machine: the crt selects RAM at the start, so the IPL ROM is no longer there.

| Address | Contents |
|---------|----------|
| `$0000-` | The program (`CRT_ORG_CODE` is `$0000`), its initialised data, and then its uninitialised data |
| `$F000-$F0FF` | The bootstrap and its stack, only until the program is unpacked |
| top of memory | The stack, growing down from `$FFFF` |

The program is unpacked in place over its packed copy, which is loaded to end at `$EFE0`, so the program (its code and initialised data) can be up to `$EFD0` (61,392) bytes: appmake checks, and says by how much if it is too big.

The uninitialised data is not on the tape: the crt zeroes it at the start (`CRT_INITIALIZE_BSS`), so appmake leaves it out of the image and it does not count against that limit. `-pragma-define:CRT_TRIM_BSS=0` keeps it in (for a program that turns `CRT_INITIALIZE_BSS` off and relies on the zeros). The uninitialised data and the stack share what is above the program.

The start-up code puts the machine in its graphics mode before `main()`: it calls `spc1500_gfx_init()` once, which sets the 6845, bit 6 of the 8255's port C (the 40 column mode), the palette and the plane priority, and clears the text layer.

# Generic console

The generic console is the default and is 40x25 characters on the 320x200 screen, drawn in the pens (the same pens as the graphics).

* A pen is a colour: 1 is blue, 2 red and 4 green, so 7 is white. The default is white (7) on black (0).
* `textcolor()` and `textbackground()` set the ink and paper pens. conio's 16 colours are mapped to the pens of the same colour (BLUE 1, GREEN 4, CYAN 5, RED 2, MAGENTA 3, BROWN and YELLOW 6, LIGHTGRAY and WHITE 7, BLACK and DARKGRAY 0, and the LIGHT colours as their dark ones); `-pragma-define:CLIB_CONIO_NATIVE_COLOUR=1` takes the colour as the pen number (0-7) instead.
* Inverse, bold and underline are the VT52 codes of the generic console: `ESC p` / `ESC q` (inverse on/off), `ESC 2` / `ESC 3` (bold) and `ESC 0` / `ESC 1` (underline).
* `console_ioctl(IOCTL_GENCON_SET_FONT32, ...)` and `IOCTL_GENCON_SET_UDGS` set the font and the UDGs.

The font in ROM is not used: the default is the same 8x8 font as the other classic targets. Scrolling moves the three planes through the I/O ports a byte at a time, which is slow.

# Graphics

`plot()`, `unplot()`, `xorplot()`, `point()`, `clg()`, `getmaxx()` and `getmaxy()` work on the 320x200 screen, and the rest of the wide graphics library (`draw()`, `drawb()`, `circle()` ...) is built on them.

The colour is the console's: `plot()` draws in the ink pen and `unplot()` in the paper pen set by `textcolor()` and `textbackground()` (or by `spc1500_gfx_ink(ink, paper)`), pens 0-7. `xorplot()` flips a pixel between the ink and the paper, `point()` is 1 for a pixel that is not pen 0, and `clg()` clears the screen to the paper pen (it is the console's clear: it leaves a palette that has been set).

    #include <graphics.h>
    #include <conio.h>
    #include <arch/spc1500.h>

    clg();
    spc1500_set_palette(6, 1);      /* pen 6 is blue (colours: 1 blue, 2 red, 4 green) */
    spc1500_gfx_ink(6, 0);          /* draw in pen 6 on pen 0 */
    plot(10, 10);
    drawb(20, 20, 100, 50);

A pixel is at `$4000 + (y & 7) * $800 + (y / 8) * 40 + x / 8` in the blue plane, bit 7 (`x & 7` = 0) leftmost, and the same `$4000` and `$8000` further on in the red and green planes; a program that draws for itself can write them directly. The 8255's port C bit 5 starts "double access" when it is set from 0 (the IPL leaves it 1: clear it first): a write to an address below `$4000` then goes to all three planes at that offset, which makes fills and clears three times faster, and any I/O read ends it.

# Keyboard

`getk()` and `fgetc_cons()` return ASCII; the `in_Inkey()`, `in_KeyPressed()` and `in_LookupKey()` of `<input.h>` read the matrix directly, with SHIFT and CTRL tables. Letters are lower case (upper with SHIFT), CTRL gives 1 to 26, the cursor keys are 11 (up), 10 (down), 8 (left) and 9 (right), RETURN is 13, ESC is 27, Backspace is 12 (127 with SHIFT: the library's `CRT_KEY_DEL` is 12) and F1-F5 are 128-132. Tab, Home, Caps Lock, Del/Ins, Graph, Hangul and Break have no code.

The matrix is read at I/O port `$1900` + the row (rows 0 to 9), and a key that is down reads as a 1 bit. The modifiers are in row 0: SHIFT is bit 1, CTRL bit 2 and Break bit 4.

The modifiers' scan codes for `in_KeyPressed()` are `IN_KEY_SCANCODE_SHIFT`, `IN_KEY_SCANCODE_CTRL` and `IN_KEY_SCANCODE_BREAK`.

# Joystick

`joystick(n)` of `<games.h>`:

| n | Device |
|---|--------|
| 1 | The hardware joystick port (the AY's port A: register 14) |
| 2 | QAOP and space |
| 3 | The keypad (the machine has none: reads nothing) |
| 4 | hjkl, s and d |
| 5 | The cursor keys and space |

# Sound

The AY-3-8910 is at I/O ports `$1C00` (the register) and `$1B00` (the data), clocked at 2 MHz. `set_psg()`, `get_psg()` and `psg_init()` of `<psg.h>` are the registers' interface and the AY players of the library use them.

The chip's two ports are used by the machine, and the library depends on that:

* Register 14 (port A) is the joystick, so the mixer (register 7) must have bit 6 clear (an input).
* Register 15 (port B) has the cassette deck's motor relay (a low pulse on bit 7 flips it) and, in bit 1, the IPL ROM select. Its idle value is `$BF`. Do not write it, and keep bit 7 of the mixer set (an output): the chip ignores writes to a port that is an input, which would leave the tape routines unable to start the deck. `psg_init()` sets the mixer to `$BF`; the tape routines set the bit themselves before they pulse the relay.

# Cassette files

`<arch/spc1500.h>` has a cassette driver that does not use the IPL ROM, in the machine's own format, so that a program can save and load its data and the files are the same as the IPL's.

    int spc1500_tape_save(const char *name, const void *addr, size_t len, const void *user, size_t ulen);
    int spc1500_tape_load_to(const char *name, void *buf, size_t len, void *user, size_t ulen);

A file is two blocks: a header (the name, up to 14 characters, the length of the data and up to 96 bytes of the program's own, `user` and `ulen`) and the data. `spc1500_tape_save()` returns 0, or -1 if it was stopped. `spc1500_tape_load_to()` passes over the files with other names, gives back the header's `ulen` user bytes and reads up to `len` bytes of data: it returns the bytes read (`len` if the file is whole, one less if the checksum failed), or -1 if no header was read.

The player presses PLAY (and RECORD to save) first. The routines wait for the deck to run, turning its motor on through the AY's port B, and turn it off at the end. Shift and Break together stop an operation (-1). Interrupts are off while they work, and their state is restored.

The format is the IPL ROM's own: a block is a leader (22000 zero bits, 40 ones, 40 zeros and a one for a header block; 11000, 20, 20 and a one for a data block), each byte as a one bit and its 8 bits, most significant first, the count of the one bits of the data as two bytes (high, low), and a one bit. A bit is a low and then a high level of the 8255's port C bit 0 (a zero is about 0.45 ms, a one about 0.9 ms); it is read at the rising edge of port B bit 1, 315 us later. The ROM writes and reads each block once. The routines are checked against it in an emulator: a tape that the ROM wrote is read by the library, and one that the library wrote is read by the library and booted by the IPL.

The blocks themselves are `asm_tape_tx_block` and `asm_tape_rx_block` (`hl` the data, `bc` its length, `e` $CC for a header block and $53 for a data block; carry set if stopped or the checksum is wrong).

# `<arch/spc1500.h>`

| Function | Meaning |
|----------|---------|
| `spc1500_gfx_init()` | The graphics mode: 40 columns, 320x200, 8 colours, the default palette, the text layer cleared (the crt0 calls it) |
| `spc1500_gfx_ink(ink, paper)` | The pens `plot`, `unplot`, `xorplot`, `clg` and the console use |
| `spc1500_set_palette(pen, colour)` | Pen 0-7 is colour 0-7 (1 blue, 2 red, 4 green) |
| `spc1500_wait_vblank()` | Wait for the start of the vertical blank (port B bit 7 of the 8255 falls) |
| `spc1500_rom_select()`, `spc1500_ram_select()` | Select the IPL ROM or RAM for reads at `$0000-$7FFF` (writes always go to RAM): while the ROM is in, the program's own code and data below `$8000` are hidden |
| `spc1500_tape_save(name, addr, len, user, ulen)` | Save a file to the cassette |
| `spc1500_tape_load_to(name, buf, len, user, ulen)` | Load a file from the cassette |

# Limitations

* Only the 40 column 320x200 screen has console and graphics support. The 80 column (640x200) and 400 line modes and the text layer exist in the hardware, but nothing in the library draws in them.
* No interrupts, file I/O or disc access in the library: the keyboard and the vertical blank are polled. The cassette is the only storage, and only in the IPL's format.
* The 8 line, 25 row screen is the IPL's 40 column timing with the character height and row counts halved, which an emulator accepts. It, the frame rate of the 40 column mode and the tape timing (copied from the IPL's own routines) are unverified on real hardware, and so is the `.wav` output.
* Tested only in MAME and on a model of the machine in z88dk-ticks (see below).

# Emulators

* [MAME](https://www.mamedev.org) `spc1500` - tested. It needs the `spc1500` ROM set (the IPL and BASIC ROMs and the fonts). Run `mame spc1500 -cass program.tap`, press `C` at the menu and start the tape from the emulator's tape control (the IPL waits for the play button). MAME has no floppy drive for this machine, so cassette is the way to load a program. The driver runs the 40 column mode at about 120 Hz rather than 60, so a program that counts frames should measure the vertical blank rather than assume a rate.
* z88dk-ticks, with `lib/ticks/memory/spc1500.lua`: a model of the machine for host tests, with RAM and the ROM overlay, the planes and palette, the keyboard matrix, the 8255, the AY and the joystick, and a cassette that plays and records `.tap` files. A program built with `zcc +spc1500` is loaded at 0 and started there with RAM selected (no IPL).

The model is run, and set by environment variables, like this:

    SPC1500_KEYS="4000000:a:1,5000000:a:0" z88dk-ticks -b lua -lua $ZCCCFG/../ticks/memory/spc1500.lua -l 0 -pc 0 -counter 100000000 -output mem.out program.bin

| Variable | Meaning |
|----------|---------|
| `SPC1500_KEYS` | `cycles:key:down,...` key events: letters, digits, return, space, escape, backspace, shift, control, the cursor keys, f1-f5, the punctuation as typed, and `joy_up`, `joy_down`, `joy_left`, `joy_right`, `joy_fire`, `joy_fire2` for the AY's port A |
| `SPC1500_SNAP` | `cycles,...`: write `spc1500-snap-<n>.ppm` (the screen) at those times; `SPC1500_PLANES` also writes the planes and registers |
| `SPC1500_TAPE` | A `.tap` to play: the tape runs while the motor is on |
| `SPC1500_TAPE_OUT` | Record what the program writes to the cassette to a `.tap` |
| `SPC1500_PORTLOG` | Write `ports.txt`: the writes to the AY and port C |
| `SPC1500_ROM`, `SPC1500_IPL` | The 32k IPL ROM, and start with it selected |
| `SPC1500_OUTDIR` | Where the files go |

# Links

* [Samsung SPC-1000](Platform-Samsung-SPC-1000) - the earlier machine, with the MC6847 video and a different cassette
* [Sharp X1](Platform---Sharp-X1) - the video the SPC-1500 is compatible with
* MAME's driver: `src/mame/samsung/spc1500.cpp`
