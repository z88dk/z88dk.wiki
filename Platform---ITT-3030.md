<!-- draft:imported -->

#  ITT-3030

## Classic library support (`+cpm -subtype=itt3030`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [ ] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
* [x] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The ITT-3030 computers are CP/M compatible, so the [same base library](Platform---CPM) can be used.

### Command Line

    zcc  +cpm -subtype=itt3030 -create-app program.c

A .dsk disc image (containing a .COM file) will be created as a result.

### Emulator hints

[MAME](http://www.mamedev.org/) will work, just skip the warning banners. 

The command line options to boot CP/M and use the created disk image will be something like:

    mame itt3030-flop1 3030mast.td0 -flop2 a.dsk

**To boot from disk, the 'B' key must be pressed, otherwise the system will stay dormant.**

After the CP/M boot, just enter 'b:a.com' to run the program.
