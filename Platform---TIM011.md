<!-- draft:imported -->

## Hardware summary

* CPU: z180 @ 12.288MHz
* RAM: 256kb
* Display: 512x256 4 shade green display (32kb VRAM)

## Classic library support (`+cpm -subtype=tim011`)

* [x] Native console output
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
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The TIM-011 usually boots into CP/M 3, so the [same base library](Platform---CPM) can be used.

The TIM-011 subtype provides support for high resolution graphics and generic console as well as producing a suitable disc image.

### Command Line

    zcc  +cpm -subtype=tim011 -create-app program.c
    zcc  +cpm -subtype=tim011 -create-app --generic-console program.c

An .img disc image (including a .COM file) will be created as a result.

This subtype is classic Z180 (`-clib=z180`). From v2.5, `-lm` links `math32_z180`. Before v2.5, `-lm` looked for genmath, which has no Z180 product, so the usual flags were `--math32` or `-lmath48_z180`. `--math48` still links `math48_z180`. `--math-dai32` and `--math-bbc` are unchanged.

### Graphics support

The resolution of the display is 512x256. Under cP/M itself a 6x10 font is used to provide a
80x24 text display. The generic console supplied by z88dk uses the more portable 8x8
font format and provides a text resolution of 64x32.

The graphics primitives by default use a resolution of 512x256, calling 
`gfx_set_fatpix(1)` will double pixels horizontally, creating a resolution of
256x256.

The machine supports a scroll register for scrolling the screen which is used by
the generic console.

### Emulators

* [MAME](http://www.mamedev.org/)
* [Boot disks](https://cloud.mail.ru/public/FaGH/Jeve8hrKJ/Diskete) - tim011pcw.img was used during development of this target

### Notes

At the CP/M prompt, whenever you enter anything else than DIR or a program file name, keyboard shortcuts will appear on the screen and you will have to restart the computer, so carefully enter your program name without any typos.
