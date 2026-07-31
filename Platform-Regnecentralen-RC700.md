<!-- draft:imported -->

# Hardware summary

* Z80 @ 4 Mhz
* 64k RAM
* Intel 8275 CRT controller
* Boots to CP/M

## Classic library support

* [x] Native console output (CP/M)
* [x] Native console input (CP/M)
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font (physical hardware requires SEM702 module installed)
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics (160x75)
* [ ] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O (CP/M)
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +cpm -subtype=rc700 program.c -create-app

will create a raw RC702 5.25" mini-floppy image suitable for use by the RC700 emulator at jbox.  8" and RC703 quad density images usable by the MAME rc700 target is currently pending.

# Screen driver

Attributes are handled as embedded characters within the display (2000 characters at $F800), being shown as a black space. As such changing an attribute will advance the printing position.

The display of the rc700 can work in several ways:

* Mode 0: with the following character set

<img width="227" height="193" alt="image" src="https://github.com/user-attachments/assets/0921e423-2341-4cf5-9cab-6de77a1ad33b" />

* Mode 1: semigraphics mode. This provides the following character set:

<img width="241" height="198" alt="image" src="https://github.com/user-attachments/assets/b8ca4978-00f5-4c3b-a2e6-1525a43fe615" />

Which provides the lores graphics used on the rc700. Note that only the capital letters are available.

These characters can be redefined on machines equipped with the optional SEM702 module and the generic console driver uses them to support a custom font. However should you do that lores graphics will not be available.

It is possible to switch between the two character sets, but at present this isn't supported transparently by z88dk. You will need to print a character which is a binary "or" combination of the following attributes:

* 0x80 - always required, indicates an attribute change
* 0x02 - Blink
* 0x04 - Semigraphic character set
* 0x10 - Reverse
* 0x20 - Underline

To switch to semigraphics mode, output 0x84. To switch back to the standard character set, output 0x80.

The attributes will persist until the next attribute character is found in the display file.

Note:  High-resolution graphics were possible with an optional module, but it was very rare, and is currently not supported in the emulators.

# Links

* [Resources and emulator](http://www.jbox.dk/rc702/index.shtm)
* [Firmware reforging against MAME - work in progress](https://github.com/ravn/rc700-gensmedet)
