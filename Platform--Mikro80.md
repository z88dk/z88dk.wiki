<!-- draft:imported -->

Hardware summary

* MHB 8080A  @ ~2Mhz
* ~54k contiguous RAM?
* Character mapped display, 64 columns × 32 rows

## Classic library support (`+mikro80`)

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
* [x] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [x] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +mikro80 program.c -create-app

A .rk8 file is produced suitable for loading as a tape file into, for example Mame.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format.

To load type:

    I

When loaded, the start + end addresses will be displayed on screen. To start the program type:

    G 0000

_Note: Low-Res graphics is currently partly broken (dstar.c is working, chessboard.c isn't), use nightly 2026-07-01 for fully working graphics._

## Keyboard handling

By default, the port uses the firmware keyboard routines. This can be quite slow at recognising keypresses so you may end up with a better experience if you enable the inkey terminal handling by supplying the option `--hardware-keyboard`

The delete/backspace key is mapped to the home key.

## Character Set

The font is fixed in ROM and contains the following characters:

![charset](images/platform/mikro80_charset.png)

# Links

* [Emu80, an emulator for several 8080-based Soviet computers, including the Mikro-80](https://emu80.org/)
