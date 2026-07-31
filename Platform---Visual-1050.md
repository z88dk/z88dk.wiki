<!-- draft:imported -->

#  Visual Technology - Visual 1050

## Classic library support (`+cpm -subtype=v1050`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [X] Lores graphics
* [x] Hires graphics (partial support)
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Visual 1050 is CP/M compatible, so the [same base library](Platform---CPM) can be used.

Library extras include the high resolution graphics support (640x300).

### Command Line

    zcc  +cpm -subtype=v1050 -create-app program.c
    zcc  +cpm -subtype=v1050 -create-app -clib=ansi program.c
    zcc  +cpm -subtype=v1050 -create-app --generic-console program.c
    zcc  +cpm -subtype=v1050 -create-app --generic-console -lgfx1050udg program.c

A .imd disc image (including a .COM file) will be created as a result.

### Generic Console mode

The Generic Console driver provides a text buffer to check the display content.
This feature is necessary for "vpeeking" the text content or running the fast 160x75 low resolution graphics (-lgfx1050udg).

### Hires and Lores Graphics

By default, 640x300 hires graphics is used. Note that `point()` is not supported in hires mode.

For 160x75 lowres graphics, use `-lgfx1050udg`, and call `clg()` to activate the graphics mode. `point()` is supported here.

### Native terminal ESC sequences

The Visual 1050 is natively able to work in VT100 mode, but the overall behavior is sightly different than when using the VT-ansi libraries.

### Emulator hints

[MAME](http://www.mamedev.org/) supports the Visual 1050. 

The system disks can be found in the Don Maslin's collection

