<!-- draft:imported -->

## Hardware Summary

* 8080

## Classic library support (`+cpm -subtype=corvette`)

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
* [ ] Lores graphics
* [ ] Hires graphics (512x256)
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

_This machine is currently being worked on, hopefully more features will be forthcoming._

## Quick start

    zcc +cpm -clib=8080 -subtype-corvette -lm -o adventure -create-app adv_a.c

This command will build two files: "adventure.com" and "adventure.kdi", the first is a CPM-executable - you can put it on a disk or disk image, the second is a ready disk image that contains "adventure.com" on it - you can directly use it with your emulator.  This disk image is not bootable.

To put an application on a bootable disk image you need to issue the next command.

    zcc +cpm -clib=8080 -subtype corvboot -lm -o adventure -create-app adv_a.c -Cz--bootfile=xxxxx

where xxxxx is the name of a file that contains two system tracks (10 KB) of your boot disk image.

These recipes use `-clib=8080`. From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects `mbf32_8080`. Try it when size or speed matters more than the IEEE format.

## Hints for emulators

#### emu80

This emulator may be used under Microsoft Windows, MacOS, and Linux.  Start it, choose platform "ПK8020 Kopвeт", add a boot disk image for drive "A" and optionally a disk image for drive "B".

To run game "adventure" if you have "adventure.kdi" in drive "B" type "B:ADVENTUR".

#### the online emulator

Its use is menu driven and quite plain.  The only hindrance may be the procedure for mounting the disk image.  At first select the image for the list of drives and select the proper drive.  Then press the magnifying glass.  Then select the I: or F: drive.  Then press the magnifying glass over a computer image and select a proper image from your local filesystem.  ATTENTION!  This emulator has sound emulation issues.

## Links

[Wikipedia](https://en.wikipedia.org/wiki/Corvette_(computer))

[emu80 emulator](https://github.com/vpyk/emu80v4)

[online emulator](http://sam.ohnopub.net:10006/pk8020/pk8020.z-chat.ru/emulator/)

[zipped boot disc image](http://litwr2.atspace.eu/corvette/empty-cpm.xz)
