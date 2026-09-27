<!-- draft:imported -->

![p 1986-06 000](https://github.com/user-attachments/assets/de13b5b0-d658-4c6c-99c5-b0acef907bb0)

# Hardware summary

* К580ВМ80А (8080) @1.77Mhz
* Up to 32k RAM
* 2k firmware ROM

## Classic library support (`+radio86`)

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
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +radio86 world.c -create-app

This will create a `.rkr` file suitable for loading into Emu80.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format.

## Mame usage

Mame requires a slightly different file format, so programs need to be compiled
with an option indicating so:

    zcc +radio86 world.c -create-app -subtype=mame

To load into Mame issue the following commands:

```
I
G0000
```

# Library facilities

The Radio-86RK was a build-at-home computer and as such there's a large number of
variants with different configurations. As a result, the z88dk port uses
the firmware to interact with the hardware. This has the following
limitations:

* Keypresses beep
* Printing is slower than it should be for a character mapped display
* The software cursors cannot be disabled
* Scrolling occurs when the bottom right hand corner is printed in

## Graphics

The default Radio-86RK character set provides 15 of the 16 characters needed to
provide a 2x2 semi-graphics grid: the missing character is probably masked
by the "beep" character code. As a result, only very lo-res graphics (64x24) are
supported and the display is substandard due to the inter-row display gap.

# Links

* [Documentation of monitor entry points](https://github.com/skiselev/radio-86rk)
* [Emu80, an emulator for several 8080-based Soviet computers, including the PK-01](https://emu80.org/)
