<!-- draft:imported -->

#  Visual Technology - Visual 1050

## Classic library support (`+cpm -subtype=northstar -lnorthstar`)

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
* [x] Hires graphics (partial support)
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Northstar Advantage is CP/M compatible, so the [same base library](Platform---CPM) can be used.

Library extras include the high resolution graphics support (640x240).

### Command Line

    zcc  +cpm -subtype=northstar -lnorthstar-create-app program.c
    zcc  +cpm -subtype=northstarsd -lnorthstar-create-app program.c
    zcc  +cpm -subtype=northstards -lnorthstar-create-app program.c

A .nsi disc image (including a .COM file) will be created as a result.



### Emulator hints

[XBEAVER emulator](https://www.cccplusplus.co.uk/xbeaver/)
[ADE advantage emulator](https://jackstrangio.au/advantage_emulator.html)

