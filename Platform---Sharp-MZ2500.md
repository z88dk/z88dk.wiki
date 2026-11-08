# Specifications

* Z80 @ 6Mhz
* YM2203 audio
* 128k Main RAM + 128k Extension RAM
* ??k VRAM

# Classic library support (`+mz2500`)

* [x] Native console output
* [x] Native console input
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
* [x] Hires graphics
* [ ] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [ ] File I/O (with `-lesxdos`, `-lp3`, `-lzxmdv`, Basic driver, … — not ndos alone)
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232 (selected rs232*.lib at link)

# Quick start

    zcc +mz2500 -create-app program.c

An autoboot .dsk image is created automatically by appmake. The main image holds programs up to 24k. A `BANK_n` section loads extra RAM. `CRT_ORG_CODE` may be 0.

`<arch/mz2500.h>` has page, palette, and disc calls.

`in_MouseMZ2500` is untested. A mouse cannot be detected. `in_MouseMZ2500Init` always returns non-zero.

In addition to "native" compiles, this machine can also run CP/M. The z88dk +cpm target supports generating discs in the required format:

    zcc +cpm -subtype=mz2500 -create-app program.c

# Generic console

The generic console is enabled by default on the mz2500. The following screen modes are supported:

* Mode 0: Text, 40x25
* Mode 1: Text, 80x25
* Mode 2: 320 by 200 graphics, drawn as 40 by 25

Text modes use 8 colours. The graphics mode uses 16 colours.

# Limitations

This port is at an early stage and support is minimal.

# Links

* [Takeda Emulator](http://takeda-toshiya.my.coocan.jp) - tested emulator
* [MZ-2500 Manual (Japanese)](http://www.8bity.cz/2017/sharp-mz-2500-user-manual/)
* CP/M discs and other software at theoldcomputer
