<!-- draft:imported -->

#  Apple II (Z80 SoftCard)

## Classic library support (`+cpm -subtype=apple2`)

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
* [x] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Z80 expansions for the Apple II are CP/M compatible, so the [same base library](Platform---CPM) can be used, but extra functionalities are available.

Library extras include the native low resolution graphics support and the 1bit sound functions.

### Command Line

    zcc  +cpm -subtype=apple2-create-app program.c

A .dsk disc image (and a .COM file) will be created as a result.

### Emulator hints

The code has been tested on AppleWin, a CP/M boot disk image is mandatory.
Open the "AppleWin Configuration" box, select "Apple ][+" in the "Input" tab enable the Microsoft CP/M SoftCard on slot 4 (or 5).

Other emulators might be working too.
