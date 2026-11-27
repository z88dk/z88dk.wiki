# Hardware Summary

* Z80 @ 4 MHz
* µPD3301 CRT controller and µPD8257 DMA controller
* Text screen of 80x25 characters, monochrome, with 2x4 semigraphics
* 16k, 32k or 64k RAM
* N-BASIC ROM
* Cassette interface

The PC-8001 is the earlier machine of the NEC PC-8000 series. The PC-8801 (see [NEC PC-8801](Platform---NEC-PC8801)) is a later machine, and N-BASIC on it is compatible. This page is about the original PC-8001. The mkII and mkIISR are not supported.

## Classic library support (`+pc8001`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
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

To load the program, start N-BASIC and get to the prompt. Load the T88 file in the emulator, then type:

    MON
    L
    G8000

For the `16k` subtype, use `GC000` in place of `G8000`.

A WAV file can also be made with `-Cz--audio`. It has not been tested on real hardware.

# Generic console modes

Change the screen mode with the `console_ioctl()` function. The following modes are supported:

* Mode 0: 80x25 text, 160x100 semigraphics
* Mode 1: 40x25 text, 80x100 semigraphics

The program starts in mode 0.

## Text modes

The screen shows monochrome text. The generic console supports the inverse and underline attributes.

A row of the screen holds up to 20 attribute changes. If you use more than 20 on one row, the extra ones do not take effect.

## Graphics modes

The only graphics are semigraphics: each character cell holds a block of 2x4 pixels. Plotting a pixel changes the character cell that holds it. Text and graphics in the same cell replace each other, so keep them in different cells.

The `plot()`, `unplot()`, `xorplot()` and `point()` functions work in this mode.

# Advanced library usage

The program does not change the stack pointer that N-BASIC sets. To use a different stack, set `REGISTER_SP`:

    zcc +pc8001 -pragma-define:REGISTER_SP=0xF000 -create-app program.c

The text screen is at `$F300` and uses 3000 bytes (25 rows of 120 bytes). The stack must not go above `$F300`.

The keyboard driver reads the key matrix directly. It does not read the shift key, so it returns lower case letters only.

# Emulator notes

An emulator that can load the T88 cassette file format is necessary. The tape loading was tested with the Takeda emulator. Screen output was also tested with MAME. Both used the N-BASIC 1.10 ROM.

When a program ends, the machine does not return to BASIC in a usable state. Reset the machine to run another program.

# Links

[PC-8000 series on Wikipedia](https://en.wikipedia.org/wiki/PC-8000_series)
