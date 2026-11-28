# Hardware Summary

* Z80 @ 4 MHz
* µPD3301 CRT controller and µPD8257 DMA controller
* Text screen of 80x25 characters, with 2x4 semigraphics. It is monochrome, and in 8 colours on the mkII
* 16k, 32k or 64k RAM
* N-BASIC ROM
* Cassette interface

The PC-8001 is the earlier machine of the NEC PC-8000 series. The PC-8801 (see [NEC PC-8801](Platform---NEC-PC8801)) is a later machine, and N-BASIC on it is compatible. This page is about the original PC-8001. The PC-8001mkII is supported with the `mk2` clib, which adds hires graphics. The mkIISR is not supported.

## Classic library support (`+pc8001`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [x] Ink colour (mkII only, with `-clib=mk2`)
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics
* [x] Hires graphics (mkII only, with `-clib=mk2`)
* [ ] PSG sound
* [ ] One bit sound
* [x] Inkey driver
* [ ] Hardware joystick
* [x] Disk sector read and write (`pc8001_disk_read()` and `pc8001_disk_write()`)
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Quick start

    zcc +pc8001 -create-app program.c

This makes **program.t88**, a tape image that many emulators can load. The program is built to run from `$8000`, for a machine with 32k or more of RAM.

For a machine with 16k of RAM, use the `16k` subtype:

    zcc +pc8001 -subtype=16k -create-app program.c

The following subtypes are supported:

    (no parameter) or 32k  ->  program runs from $8000
    16k                    ->  program runs from $C000
    allram                 ->  mkII only, the program runs from $0000 with the ROM switched out
    disk                   ->  mkII only, as allram, on a bootable disc (a .d88 file)

The subtype is the memory map and the way the program is loaded. The `mk2` clib is the library with the hires graphics. Hires needs the program to run with the ROM switched out, so `-clib=mk2` selects `allram` itself: the subtypes `16k` and `32k` have no effect with it, and `-clib=mk2 -subtype=allram` is the same as `-clib=mk2`. The other way round, `-subtype=allram` on its own makes an allram program without the hires code, and it works with the other clibs, for example `-clib=ansi`.

| Options | The program runs from | Tape | Hires |
|---------|-----------------------|------|-------|
| (none), `-subtype=32k` | `$8000` | `MON`, `L`, `G8000` | no |
| `-subtype=16k` | `$C000` | `MON`, `L`, `GC000` | no |
| `-subtype=allram` | `$0000` | `MON`, `L`, `GE000` | no |
| `-clib=mk2` | `$0000` | `MON`, `L`, `GE000` | yes |

To load the program, start N-BASIC and get to the prompt. Load the T88 file in the emulator, then type:

    MON
    L
    G8000

For the `16k` subtype, use `GC000` in place of `G8000`.

A WAV file can also be made with `-Cz--audio`. It has not been tested on real hardware.

For a PC-8001mkII with hires graphics, use the `mk2` clib:

    zcc +pc8001 -clib=mk2 -create-app program.c

The mk2 clib builds the program as [allram](#running-without-the-rom-mkii), so the tape has a bootstrap first: load it with `MON`, `L` and `GE000`.

# Generic console modes

Change the screen mode with the `console_ioctl()` function. The following modes are supported:

* Mode 0: 80x25 text, 160x100 semigraphics
* Mode 1: 40x25 text, 80x100 semigraphics
* Mode 2: 80x25 text, 640x200 mono graphics (`-clib=mk2` only)
* Mode 3: 40x25 text, 320x200 4 colour graphics (`-clib=mk2` only)

Add 32 to mode 3 to choose the other colour set (see [Colours](#colours)).

The program starts in mode 0. Without `-clib=mk2`, `console_ioctl()` returns an error for modes 2 and 3.

## Text modes

The generic console supports the inverse, underline and blink attributes. The original machine shows monochrome text. The mkII, with `-clib=mk2`, shows the text in colour: use `textcolor()`.

A row of the screen holds up to 20 attribute changes. If you use more than 20 on one row, the extra ones do not take effect. In colour a change of colour and a change of attribute each use one of the 20, so a row with a lot of colour changes runs out sooner.

## Colours

`textcolor()` takes the conio colours. They are mapped to the eight colours of the machine (black, blue, red, magenta, green, cyan, yellow and white). The light colours are the same as the dark ones, and brown is red.

| Where | What `textcolor()` sets |
|-------|-------------------------|
| Text, mkII | The colour of the text. The paper colour is not supported. |
| Text, original machine | Nothing: it is monochrome. |
| `plot()` in the semigraphics modes, mkII | The colour of the plotted cell. A cell has one colour. |
| Mode 3 | The colour of `plot()` and of bitmapped text. `textbackground()` sets the paper of bitmapped text. |
| Mode 2 | Nothing: the graphics have one colour. |

Mode 3 has four colours at a time. Pixel value 3 is white. The first three are black, red and green, or, if you add 32 to the mode number, blue, magenta and cyan:

    int mode = 3 + 32;
    console_ioctl(IOCTL_GENCON_SET_MODE, &mode);

A colour that is not in the colour set in use is shown as white. Black in the second set is the same as blue, which is pixel value 0.

To use the colours of the machine and not the conio ones, set `CLIB_CONIO_NATIVE_COLOUR`:

    zcc +pc8001 -clib=mk2 -pragma-define:CLIB_CONIO_NATIVE_COLOUR=1 ...

The colours are then 0 to 7, as bits 1 (blue), 2 (red) and 4 (green), and in mode 3 they are the pixel values 0 to 3.

## Graphics modes

The only graphics are semigraphics: each character cell holds a block of 2x4 pixels. Plotting a pixel changes the character cell that holds it. Text and graphics in the same cell replace each other, so keep them in different cells.

The `plot()`, `unplot()`, `xorplot()` and `point()` functions work in this mode.

## Hires graphics (mkII)

With `-clib=mk2`, modes 2 and 3 show a graphics screen under the text. The text stays on top and the graphics keep their own pixels. Use `cleargraphics()` (or `clg()`) to clear the graphics. `clrscr()` clears the text.

* Mode 2 is 640x200 with one colour (white).
* Mode 3 is 320x200 with four colours. Use `textcolor()` to choose the colour that `plot()` draws. See [Colours](#colours).

In the hires modes, `getmaxx()` and `getmaxy()` return the size of the graphics screen. The other graphics functions, such as `drawb()` and `circle()`, work as in the semigraphics mode.

The graphics RAM is paged in at `$8000` to `$BFFF`. The routines that run while it is paged in are at the start of the program, below `$8000`, so a program of any size works, and the font and the UDGs can be anywhere. Your own code does not run while the graphics RAM is paged in.

### Text on the graphics screen

By default the text stays on the text layer, over the graphics. If you set a font, the console draws the characters as bitmaps on the graphics screen instead. Set the font in one of two ways:

    zcc +pc8001 -clib=mk2 -pragma-redirect:CRT_FONT=_font_8x8_zx_system -create-app program.c

or in the program, with `console_ioctl(IOCTL_GENCON_SET_FONT32, &addr)`. The list of fonts is on the [generic console](Classic-GenericConsole) page.

* In mode 2, the screen is 80 columns by 25 rows.
* In mode 3, the screen is 40 columns by 25 rows. Use `textcolor()` and `textbackground()` to set the colours of the characters and their background.
* `clrscr()` clears the graphics screen as well as the text layer.
* The inverse, underline and bold attributes work. User defined graphics (characters 128 and above) work when you set them with `IOCTL_GENCON_SET_UDGS`.
* `cvpeek()` reads a character back, but it does not find characters that were printed bold or underlined.

The hires modes have not been tested on real hardware.

# Joystick

The PC-8001 has no joystick port, so `joystick(n)` of `<games.h>` reads keys:

| n | Device |
|---|--------|
| 1 | `qaop`, `m` and `n` (right is `p`, left is `o`, down is `a`, up is `q`) |
| 2 | The keypad: `6`, `4`, `2`, `8`, `5` and `0` |
| 3 | `hjkl`, `s` and `d` |
| 4 | The cursor keys and space |

The machine has only the up and right cursor keys. For down and left, hold shift with them. The return value has the bits `MOVE_RIGHT`, `MOVE_LEFT`, `MOVE_DOWN`, `MOVE_UP`, `MOVE_FIRE` and `MOVE_FIRE2` of `<games.h>`.

# Sound

The machine has a buzzer, which is controlled by bit 5 of port `$40`. It is not a speaker that the processor drives at audio rate: the buzzer sounds a tone of fixed pitch for as long as the bit is set. N-BASIC's `BEEP` command and its bell character set the bit and clear it again after about a quarter of a second.

The program can choose when the tone starts and for how long it sounds. It cannot choose the pitch. For this reason the one bit sound functions of `<sound.h>` that make a tone by switching the bit quickly, such as `bit_beep()`, `bit_fx()` and `bit_play()`, do not give a clean sound on this machine. They link and make a noise, but it is not the sound that they make on other machines.

To switch the buzzer on and off, use `pc8001_buzzer()` of `<arch/pc8001.h>`:

    pc8001_buzzer(1);   // the tone starts
    msleep(500);
    pc8001_buzzer(0);   // and stops

The function keeps the other bits of port `$40` as N-BASIC has them.

There is no sound chip.

# Advanced library usage

Target specific extras are listed in the `<arch/pc8001.h>` header: the I/O ports as `__sfr` and notes on the hardware, the text and graphics screen layouts, and the scan codes of the modifier keys (`IN_KEY_SCANCODE_SHIFT` and others) for `in_KeyPressed()`.

The program does not change the stack pointer that N-BASIC sets. To use a different stack, set `REGISTER_SP`:

    zcc +pc8001 -pragma-define:REGISTER_SP=0xF000 -create-app program.c

The text screen is at `$F300` and uses 3000 bytes (25 rows of 120 bytes). The stack must not go above `$F300`.

The keyboard driver reads the key matrix directly. It supports the shift and control keys, the cursor keys and F1 to F5. Use `in_Inkey()` to read the keyboard without waiting.

The function keys return 128 to 132 (F1 to F5), and 133 to 137 with shift. Shift with the up key gives down, and shift with the right key gives left.

# Running without the ROM (mkII)

The PC-8001mkII can put RAM in place of the ROM at `$0000` to `$7FFF`. With the `allram` subtype the program is built to run from `$0000`, and it has all of the memory except the text screen at `$F300`:

    zcc +pc8001 -subtype=allram -create-app program.c

For hires graphics as well, add `-clib=mk2`. There is no N-BASIC to return to: when `main()` returns, the machine halts.

The tape has two files. The first is a short bootstrap that loads at `$E000`. The second is the program. Load them like this:

    MON
    L
    GE000

The `L` command loads the bootstrap, and `GE000` starts it. The bootstrap writes to the RAM under the ROM, calls the ROM's own tape routine to read the program over the ROM, then switches the RAM in and starts the program. The ROM's tape routine needs the cassette to be playing, so the emulator has to keep the tape running after the bootstrap.

This has been tested in the Takeda emulator, not on real hardware. The bootstrap uses the memory control port `$E2` (bit 4 to write to the RAM under the ROM, bit 0 to read the RAM) as Takeda has it, and the routines of the ROM that are listed in `lib/target/pc8001/def/pc8001.def`. The original PC-8001 has no way to do this that the emulators show.

# Disks

The PC-8001 reads discs through a disk unit with a Z80 of its own (the PC-80S31). The mkII has the host side of it built in. The drives are 5.25" and single sided, with 40 tracks of 16 sectors of 256 bytes.

`pc8001_disk_read()` and `pc8001_disk_write()` of `<arch/pc8001.h>` read and write whole sectors:

    #include <arch/pc8001.h>

    unsigned char buf[512];

    pc8001_disk_read(0, 5, 1, 2, buf);    // drive 0, track 5, sector 1, two sectors

The first sector of a track is 1, and a run of sectors carries on to the next track after sector 16. They return 0, or 1 if the unit reports an error. Interrupts must be off. They talk to the unit directly and need no ROM, so they work in the allram programs as well as the others.

## Booting from a disc (mkII)

The `disk` subtype makes a disc image that the mkII boots by itself:

    zcc +pc8001 -subtype=disk -create-app program.c

This makes **program.d88**. Put it in drive 1 and reset. The program is built as [allram](#running-without-the-rom-mkii) and starts at `$0000`, and the program must end below `$E000`. The first sector of the disc loads at `$C000`, moves itself to `$E000`, and reads the rest of the program over the ROM. The program uses only the first side of the disc, so it takes up to 40 tracks. `-clib=mk2` can be used with it for the hires graphics.

This has been tested in MAME. It has not been tested in Takeda or on real hardware.

# Emulator notes

An emulator that can load the T88 cassette file format is necessary. The tape loading was tested with the Takeda emulator. Screen output was also tested with MAME. Both used the N-BASIC 1.10 ROM.

When a program ends, the machine does not return to BASIC in a usable state. Reset the machine to run another program.

# Links

[PC-8000 series on Wikipedia](https://en.wikipedia.org/wiki/PC-8000_series)
