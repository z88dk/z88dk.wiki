# Hardware Summary

* 8080 compatible processor at 1.78 MHz
* 64k RAM and a 16k ROM that holds BASIC
* Text screens of 40x24 and 32x24 characters, and a 256x192 graphics screen
* 16 palette entries (in MAME), two of which are black
* Cassette interface
* One bit speaker and two joystick ports

The PK-8000 is a Soviet home computer. MAME lists the Vesta and the Sura/Hobby, both from 1987. This port works on both. The PK8002 Elf is not supported.

## Classic library support (`+pk8000`)

* [ ] Native console output
* [ ] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics (256x192 with colour)
* [ ] PSG sound
* [ ] One bit sound
* [x] Inkey driver (not tested)
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Quick start

    zcc +pk8000 -create-app -o program program.c

This makes two tape files:

| File | Use |
|------|-----|
| **program.wav** | A sound file of the tape. MAME loads this file. |
| **program.cas** | The same tape in the fMSX CAS format. |

The program runs from `$4000`. The name on the tape is the first six characters of the name that you give with `-o`.

To load the program, start BASIC and wait for the `Ok` prompt. Play the tape, then type:

    BLOAD"progra",R

BASIC loads the program and runs it. The tape of a small program plays for about 50 seconds.

When `main()` returns, the program returns to BASIC. BASIC clears the screen and sets its own screen mode again.

## The tape speed

The ROM of the machine writes tones of about 2200 Hz and 1100 Hz. It loads tapes with tones up to about 2400 Hz and 1200 Hz. The usual MSX tones of `appmake` are 2756 Hz and 1378 Hz, and the ROM does not load them. The `pk8000` target passes `--slow` to `appmake`, and the tape then has the speed of the ROM.

MAME converts a CAS file to sound at the faster speed, so MAME does not load the **.cas** file. Use the **.wav** file in MAME.

# Generic console modes

Change the screen mode with the `console_ioctl()` function. The following modes are supported:

* Mode 0: 40x24 text, with a character of 6x8 pixels
* Mode 1: 32x24 text, with a character of 8x8 pixels
* Mode 2: 256x192 graphics, with 32x24 text drawn on the graphics

The program starts in mode 0. Changing the mode clears the screen.

    #include <sys/ioctl.h>

    int mode = 2;
    console_ioctl(IOCTL_GENCON_SET_MODE, &mode);

## Colours

`textcolor()`, `textbackground()` and `bordercolor()` take the conio colours. The machine has 15 different colours, and the library maps each conio colour to the nearest one. The machine has no dark grey, so dark grey shows as light grey.

| Mode | What `textcolor()` and `textbackground()` set |
|------|-----------------------------------------------|
| 0 | The colours of the whole screen. The screen has one pair of colours. |
| 1 | The colours of the whole screen. The hardware keeps a pair for each group of 8 character codes, and the library sets all of them to the same pair. |
| 2 | The colours of the text that you print, and the colours of the pixels that you plot. See [Graphics](#graphics-mode-2). |

The border colour is the same as the paper colour in mode 0. `bordercolor()` has an effect in modes 1 and 2 only.

## Graphics (mode 2)

The graphics functions of `<graphics.h>` work in mode 2. These functions were tested: `plot()`, `unplot()`, `xorplot()`, `point()`, `draw()`, `drawb()`, `drawr()`, `circle()` and `putsprite()`. The `clga()` function is not available. Use `clg()` to clear the screen.

The screen holds one pair of colours (ink and paper) for each row of 8 pixels. `plot()` and `xorplot()` set the pair of the row to the current `textcolor()` and `textbackground()`. This changes the colour of the other pixels in the same row of 8 pixels. If you plot two colours in one row, the colour that you plot last shows for the whole row. `unplot()` does not change the colours.

`clg()` and `clrscr()` clear the pixels, and they set the colours of the whole screen to the current ink and paper.

    #include <conio.h>
    #include <graphics.h>

    textcolor(YELLOW);
    circle(128, 96, 40, 1);
    textcolor(WHITE);
    drawb(10, 10, 100, 50);

Text in mode 2 is drawn as pixels. Each scroll of the screen moves the whole bitmap, so it is slow. The `cvpeek()` function finds a character by comparing the pixels with the font, and it is slow as well.

## Fonts and UDGs

The program starts with the `font_8x8_zx_system` font for the characters 32 to 127. The characters 0 to 31 and 128 to 255 come from the ROM of the machine.

Mode 0 shows only the left 6 pixels of each character, so some letters of the ZX font look cut off. A font that is 6 pixels wide looks better in that mode, for example `font_8x8_msx_system`. To choose another font at build time, set `CRT_FONT`:

    zcc +pk8000 -pragma-redirect:CRT_FONT=_font_8x8_msx_system -create-app -o program program.c

To change the font in the program, use `console_ioctl()`. The argument is a pointer to a variable that holds the address of the data.

    unsigned char font[96 * 8];     // the characters 32 to 127, 8 bytes each
    unsigned char udgs[128 * 8];    // the characters 128 to 255, 8 bytes each

    int addr = (int)font;
    console_ioctl(IOCTL_GENCON_SET_FONT32, &addr);

    addr = (int)udgs;
    console_ioctl(IOCTL_GENCON_SET_UDGS, &addr);

All the modes use the same font. In the text modes, the screen shows a new font at once, also for the text that is already on the screen. In mode 2 the text is drawn as pixels, so the new font affects only the text that you print after it. `cvpeek()` finds a character from the new font and from the UDGs.

# Keyboard

The inkey driver reads the key matrix and gives the Latin letters. The function keys return 128 to 132 (F1 to F5). The machine can also type Cyrillic letters, and the library does not support them. The driver has not been tested.

# Advanced library usage

The video chip reads the RAM only. The text and graphics tables are in the RAM at `$0000` to `$3FFF`, under the ROM. A write by the processor goes to the RAM, but a read gives the ROM. The library pages the RAM in for each read of the screen and pages the ROM back. It does this with interrupts disabled, and it leaves them disabled. Programs on this target run with interrupts off.

If your own code reads the screen memory, call `swapgfxbk()` before and `swapgfxbk1()` after.

The memory map of a program is:

| Address | Use |
|---------|-----|
| `$0000` to `$3FFF` | The ROM, with the screen tables in the RAM under it |
| `$4000` | The program |
| `$F000` | The top of the stack |
| `$F800` and up | The workspace of BASIC |

The screen tables are:

| Mode | Address | Content |
|------|---------|---------|
| 0, 1 | `$0000` | Text. A row has 64 bytes in mode 0 and 32 bytes in mode 1. |
| 2 | `$0000` to `$17FF` | Pixels. The byte of a pixel (x, y) is at `((y >> 3) << 8) \| (x & $F8) \| (y & 7)`. Bit 7 is the left pixel. |
| 2 | `$1800` | The name table. It holds 0 to 255 in each third of the screen. |
| 2 | `$2000` to `$37FF` | Colours, in the same layout as the pixels. The ink is the low nibble and the paper is the high nibble. |
| All | `$3800` | The font. The library copies it from the ROM when the program starts. |

# Emulator notes

The port was tested in MAME with the `vesta` driver and the **.wav** file:

    mame vesta -cass program.wav

Wait for the `Ok` prompt of BASIC before you type. To type the quote mark in MAME, hold Left Alt and press `2`.

Alternatively, the Emu80 emulator can be used, it can load .cas files instantly using the "Load & Run" function.

The port has not been tested on a real machine.

# Links

* [MAME driver for the PK-8000](https://github.com/mamedev/mame/blob/master/src/mame/ussr/pk8000.cpp)
* [Emu80, an emulator for several 8080-based Soviet computers, including the PK-8000](https://emu80.org/)
