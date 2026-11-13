# Hardware summary

* Z80 at 4 MHz
* 64k RAM and a 32k IPL ROM
* MC6845 CRT controller, 3 colour planes of 16k, 320x200
* AY-3-8910 sound chip. Port A is the joystick port. Port B drives the motor relay of the cassette deck.
* 8255 PPI: cassette in and out, the vertical blank bit, the printer, and the 40 or 80 column and double access bits
* A keyboard matrix read through I/O ports, a built-in cassette deck, a joystick port (MSX style) and an optional external 5.25" floppy drive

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


# Quick start

    zcc +spc1500 -create-app program.c

`program.tap` is a cassette image in the format that [MAME](https://www.mamedev.org) reads. It has one byte, `0` or `1`, for each bit of the tape. To get a `.wav` file as well, add `-Cz--wav`. Use the `.wav` file for the cassette input of a real machine.

To run the program:

1. Reset the machine. The IPL shows a menu: `F` (floppy system), `R` (ROM BASIC) and `C` (cassette system).
2. Press `C`. The IPL says it is looking for a program from CMT and asks you to push the play button.
3. Start the tape. The IPL finds the program and prints its name. It then loads the program and runs it.

Loading takes about 15 seconds for the leader, plus about 7 ms for each byte of the packed size. A 27k packed program takes about 3.5 minutes.

The tape has three blocks in the format of the machine:

1. A header.
2. A 128 byte bootstrap. The IPL loads exactly this much at `$0000` and runs it.
3. The program, packed with ZX0.

The bootstrap moves itself to `$F000`. It loads the packed program with the tape loader of the IPL ROM, so that the program ends at `$EFE0`. It then selects RAM, unpacks the program to `$0000` and starts it.

Options of `appmake +spc1500`:

| Option | Meaning |
|--------|---------|
| `-b`, `--binfile` | The linked binary |
| `-c`, `--crt0file` | The crt0 file used in linking (for its map) |
| `-o`, `--output` | Name of the .tap file |
| `--name` | The name the IPL prints, up to 14 characters (default: the name of the binary, in capitals) |
| `--wav` | Also write a .wav file (44.1 kHz, 8 bit, mono) |

# Memory

The program is linked at `$0000`. It has the whole machine, because the crt selects RAM at the start and the IPL ROM is then not visible.

| Address | Contents |
|---------|----------|
| `$0000-` | The program (`CRT_ORG_CODE` is `$0000`), its initialised data, and then its uninitialised data |
| `$F000-$F0FF` | The bootstrap and its stack, only until the program is unpacked |
| top of memory | The stack, growing down from `$FFFF` |

The program is unpacked in place over its packed copy. The packed copy is loaded to end at `$EFE0`. The code and initialised data of the program can therefore be up to `$EFD0` (61,392) bytes. If the program is too big, appmake says by how much.

The uninitialised data is not on the tape. The crt sets it to zero at the start (`CRT_INITIALIZE_BSS`), so appmake leaves it out of the image and it does not count against the limit. To keep it in the image, use `-pragma-define:CRT_TRIM_BSS=0`. Do this if the program turns `CRT_INITIALIZE_BSS` off and needs the zeros. The uninitialised data and the stack share the memory above the program.

The start-up code puts the machine in its graphics mode before `main()`. It calls `spc1500_gfx_init()` once. This sets the 6845, bit 6 of port C of the 8255 (the 40 column mode), the palette and the plane priority. It also clears the text layer.

# Generic console

The generic console is the default. It is 40x25 characters on the 320x200 screen. It draws in the pens, the same pens as the graphics.

* A pen is a colour: 1 is blue, 2 is red and 4 is green. Pen 7 is white. The default is white (7) on black (0).
* `textcolor()` and `textbackground()` set the ink and paper pens. The 16 colours of conio map to the pens of the same colour: BLUE 1, GREEN 4, CYAN 5, RED 2, MAGENTA 3, BROWN and YELLOW 6, LIGHTGRAY and WHITE 7, BLACK and DARKGRAY 0. The LIGHT colours map as their dark ones. To give the colour as a pen number (0-7), use `-pragma-define:CLIB_CONIO_NATIVE_COLOUR=1`.
* Inverse, bold and underline use the VT52 codes of the generic console: `ESC p` / `ESC q` (inverse on/off), `ESC 2` / `ESC 3` (bold) and `ESC 0` / `ESC 1` (underline).
* `console_ioctl(IOCTL_GENCON_SET_FONT32, ...)` and `IOCTL_GENCON_SET_UDGS` set the font and the UDGs.

The console does not use the font in ROM. The default is the same 8x8 font as the other classic targets. Scrolling is slow, because it moves the three planes through the I/O ports one byte at a time.

# Graphics

`plot()`, `unplot()`, `xorplot()`, `point()`, `clg()`, `getmaxx()` and `getmaxy()` work on the 320x200 screen. The rest of the wide graphics library (`draw()`, `drawb()`, `circle()` and so on) uses them.

The colour is the colour of the console. `plot()` draws in the ink pen. `unplot()` draws in the paper pen. Set them with `textcolor()` and `textbackground()`, or with `spc1500_gfx_ink(ink, paper)`. The pens are 0-7. `xorplot()` flips a pixel between the ink and the paper. `point()` is 1 for a pixel that is not pen 0. `clg()` clears the screen to the paper pen. It is the clear of the console, so it keeps a palette that you set.

    #include <graphics.h>
    #include <conio.h>
    #include <arch/spc1500.h>

    clg();
    spc1500_set_palette(6, 1);      /* pen 6 is blue (colours: 1 blue, 2 red, 4 green) */
    spc1500_gfx_ink(6, 0);          /* draw in pen 6 on pen 0 */
    plot(10, 10);
    drawb(20, 20, 100, 50);

In the blue plane, a pixel is at `$4000 + (y & 7) * $800 + (y / 8) * 40 + x / 8`. Bit 7 (`x & 7` = 0) is the leftmost pixel. The red and green planes are at the same address plus `$4000` and `$8000`. A program can write to the planes directly.

Bit 5 of port C of the 8255 starts "double access" when it changes from 0 to 1. The IPL leaves the bit at 1, so clear it first. A write to an address below `$4000` then goes to all three planes at that offset. Fills and clears are three times faster. Any I/O read ends double access.

# Keyboard

`getk()` and `fgetc_cons()` return ASCII. The `in_Inkey()`, `in_KeyPressed()` and `in_LookupKey()` functions of `<input.h>` read the matrix directly, with SHIFT and CTRL tables.

* Letters are lower case (upper case with SHIFT).
* CTRL gives 1 to 26.
* The cursor keys are 11 (up), 10 (down), 8 (left) and 9 (right).
* RETURN is 13 and ESC is 27.
* Backspace is 12 (127 with SHIFT). The library `CRT_KEY_DEL` is 12.
* F1-F5 are 128-132.
* Tab, Home, Caps Lock, Del/Ins, Graph, Hangul and Break have no code.

The matrix is read at I/O port `$1900` plus the row (rows 0 to 9). A key that is down reads as a 1 bit. The modifiers are in row 0: SHIFT is bit 1, CTRL is bit 2 and Break is bit 4.

The scan codes of the modifiers for `in_KeyPressed()` are `IN_KEY_SCANCODE_SHIFT`, `IN_KEY_SCANCODE_CTRL` and `IN_KEY_SCANCODE_BREAK`.

# Joystick

`joystick(n)` of `<games.h>`:

| n | Device |
|---|--------|
| 1 | The hardware joystick port (port A of the AY, register 14) |
| 2 | QAOP and space |
| 3 | The keypad (the machine has none, so it reads nothing) |
| 4 | hjkl, s and d |
| 5 | The cursor keys and space |

# Sound

The AY-3-8910 is at I/O ports `$1C00` (the register) and `$1B00` (the data). Its clock is 2 MHz. `set_psg()`, `get_psg()` and `psg_init()` of `<psg.h>` are the register interface. The AY players of the library use them.

The machine uses the two ports of the chip, and the library depends on this:

* Register 14 (port A) is the joystick. Bit 6 of the mixer (register 7) must be clear (an input).
* Register 15 (port B) has the motor relay of the cassette deck (a low pulse on bit 7 flips it). Bit 1 selects the IPL ROM. The idle value is `$BF`. Do not write to this register.
* Keep bit 7 of the mixer set (an output). The chip ignores writes to a port that is an input, and then the tape routines cannot start the deck. `psg_init()` sets the mixer to `$BF`. The tape routines set the bit themselves before they pulse the relay.

# Cassette files

`<arch/spc1500.h>` has a cassette driver. It does not use the IPL ROM. It uses the format of the machine, so the files are the same as the files of the IPL. A program can save and load its data.

    int spc1500_tape_save(const char *name, const void *addr, size_t len, const void *user, size_t ulen);
    int spc1500_tape_load_to(const char *name, void *buf, size_t len, void *user, size_t ulen);

A file is two blocks: a header and the data. The header has the name (up to 14 characters), the length of the data and up to 96 bytes of data of the program (`user` and `ulen`).

`spc1500_tape_save()` returns 0, or -1 if it was stopped.

`spc1500_tape_load_to()` skips the files that have other names. It gives back the `ulen` user bytes of the header and reads up to `len` bytes of data. It returns the number of bytes read: `len` if the file is whole, or one less if the checksum failed. It returns -1 if it did not read a header.

The player must press PLAY first (and RECORD to save). The routines wait for the deck to run. They turn its motor on through port B of the AY and turn it off at the end. Shift and Break together stop an operation (-1). Interrupts are off while the routines work. Their state is restored at the end.

The format is the format of the IPL ROM:

* A block starts with a leader. A header block has 22000 zero bits, 40 ones, 40 zeros and a one. A data block has 11000, 20, 20 and a one.
* Each byte is a one bit and then its 8 bits, most significant first.
* After the data come the count of the one bits of the data as two bytes (high, low), and a one bit.
* A bit is a low level and then a high level of bit 0 of port C of the 8255. A zero is about 0.45 ms. A one is about 0.9 ms.
* The reader samples the bit at the rising edge of bit 1 of port B, 315 us later.
* The ROM writes and reads each block once.

In an emulator, the library reads a tape that the ROM wrote. The IPL boots a tape that the library wrote, and the library reads it.

The blocks themselves are `asm_tape_tx_block` and `asm_tape_rx_block`. `hl` is the data, `bc` is its length, and `e` is $CC for a header block or $53 for a data block. Carry is set if the operation was stopped or the checksum is wrong.

# `<arch/spc1500.h>`

| Function | Meaning |
|----------|---------|
| `spc1500_gfx_init()` | The graphics mode: 40 columns, 320x200, 8 colours, the default palette, the text layer cleared (the crt0 calls it) |
| `spc1500_gfx_ink(ink, paper)` | The pens that `plot`, `unplot`, `xorplot`, `clg` and the console use |
| `spc1500_set_palette(pen, colour)` | Pen 0-7 is colour 0-7 (1 blue, 2 red, 4 green) |
| `spc1500_wait_vblank()` | Wait for the start of the vertical blank (bit 7 of port B of the 8255 falls) |
| `spc1500_rom_select()`, `spc1500_ram_select()` | Select the IPL ROM or RAM for reads at `$0000-$7FFF` (writes always go to RAM). While the ROM is selected, the code and data of the program below `$8000` are hidden |
| `spc1500_tape_save(name, addr, len, user, ulen)` | Save a file to the cassette |
| `spc1500_tape_load_to(name, buf, len, user, ulen)` | Load a file from the cassette |

# Limitations

* Only the 40 column 320x200 screen has console and graphics support. The hardware has an 80 column (640x200) mode, a 400 line mode and a text layer. Nothing in the library draws in them.
* The library has no interrupts, file I/O or disc access. The keyboard and the vertical blank are polled. The cassette is the only storage, and only in the format of the IPL.
* The 8 line, 25 row screen uses the 40 column timing of the IPL with the character height and row counts halved. An emulator accepts it. This screen, the frame rate of the 40 column mode, the tape timing (copied from the routines of the IPL) and the `.wav` output are not verified on real hardware.
* The code is tested only in MAME and on a model of the machine in z88dk-ticks (see below).

# Emulators

* [MAME](https://www.mamedev.org) `spc1500` - tested. It needs the `spc1500` ROM set (the IPL and BASIC ROMs and the fonts). Run `mame spc1500 -cass program.tap`. Press `C` at the menu and start the tape from the tape control of the emulator (the IPL waits for the play button). MAME has no floppy drive for this machine, so the cassette is the way to load a program. The driver runs the 40 column mode at about 120 Hz, not 60 Hz. If a program counts frames, it must measure the vertical blank and not assume a rate.
* z88dk-ticks, with `lib/ticks/memory/spc1500.lua`. This is a model of the machine for host tests. It has RAM and the ROM overlay, the planes and palette, the keyboard matrix, the 8255, the AY and the joystick. It also has a cassette that plays and records `.tap` files. A program built with `zcc +spc1500` is loaded at 0 and started there with RAM selected (no IPL).

To run the model, use a command like this. Environment variables set the options.

    SPC1500_KEYS="4000000:a:1,5000000:a:0" z88dk-ticks -b lua -lua $ZCCCFG/../ticks/memory/spc1500.lua -l 0 -pc 0 -counter 100000000 -output mem.out program.bin

| Variable | Meaning |
|----------|---------|
| `SPC1500_KEYS` | `cycles:key:down,...` key events. Keys: letters, digits, return, space, escape, backspace, shift, control, the cursor keys, f1-f5 and the punctuation as typed. For port A of the AY: `joy_up`, `joy_down`, `joy_left`, `joy_right`, `joy_fire`, `joy_fire2` |
| `SPC1500_SNAP` | `cycles,...`: write `spc1500-snap-<n>.ppm` (the screen) at those times. `SPC1500_PLANES` also writes the planes and registers |
| `SPC1500_TAPE` | A `.tap` to play. The tape runs while the motor is on |
| `SPC1500_TAPE_OUT` | Record what the program writes to the cassette to a `.tap` |
| `SPC1500_PORTLOG` | Write `ports.txt`: the writes to the AY and port C |
| `SPC1500_ROM`, `SPC1500_IPL` | The 32k IPL ROM, and start with it selected |
| `SPC1500_OUTDIR` | Where the files go |

# Links

* MAME's driver: `src/mame/samsung/spc1500.cpp`
