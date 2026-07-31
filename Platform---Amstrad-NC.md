<!-- draft:verified -->

![](images/platform/nc200.jpg)

## Verified subtypes (this tree)

| Subtype | Role | Smoke |
|---------|------|--------|
| `default` / card sizes | ROM card images | cfg |
| `ram` | RAM / COM style | cfg |
| `floppy` | fat/msxdos style disc | cfg |
| **`ncboot`** | NC200 bootable disc image (v2.4) | **OK** — `zcc +nc -subtype=ncboot -clib=nc200 -create-app` produced `*.img` |

Also: generic console, inkey, graphics fixes per changelog v2.4 (see capability checklist below).

### Amstrad NC family portable computers

This port covers the Amstrad NC-100, NC-150, NC-200 models and the NTS  Dreamwriter 225.

Other NTS-Dreamwriter models and clones are based on the NEC V20 CPU rather than on the Z80 and aren't supported.

## Hardware summary

* Z80 @ 4.606MHz
* 64/128k RAM
* LCD 480x64 (NC100) 480x128 (NC200)

## Classic library support

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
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
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

## Quick start - NC100

### Program to be stored onto the PCMCIA card

    zcc +nc -create-app application.c

A file with the ".ROM" extension will be created.

You need to rename it to "nc100.card" (or nc150, nc200) to run it on the emulator: press CTRL-X (Fn-X) to start the program.

### Program to be loaded (transferred) into RAM

    zcc +nc -subtype=ram -lm -create-app application.c

Press CTRL-B (Fn-B) to enter the BASIC interpreter, then use the *LOAD command.

Loader example:

    10 IF LOMEM>=&5400 THEN PRINT "Error - need 19k of lower memory free!":END
    20 *LOAD A.COM 8C00
    30 CALL &8C00

## Quick start - NC200

### Program to be stored onto the PCMCIA card

    zcc +nc  -clib=nc200 -create-app application.c

### Creating a bootable floppy

    zcc +nc  -clib=nc200 -subtype=ncboot -create-app application.c

Use Fn-R to boot the disc from the main menu

## Graphics

The monochrome graphics library is present, by default the NC100 model is supported, use `-clib=nc200` to support the higher resolution of the nc200.

In CP/M mode the "-lgfxzcn" option will permit a 480x64 resolution on the NC-100.

## Emulators - NC100 emulator

The NC100 emulator by Ian Collier and Russell Marks has been recently ported to the SDL library, and now is available on many more platforms.  Moreover all the existing models are supported (NC-100, NC-150, NC-200).

### Memory card usage

The built program (with .ROM extension) needs to be renamed to "nc100.card", "nc150.card" or "nc200.card";   after starting the emulation, press CRTL-X to run the program on the card.

### ZCN

The tools will edit directly "nc100.card" (you eventually need to rename it to nc150.card or nc200.card to run on different models):
    zcnformat a:
    zcnput A.COM a:

To run the emulation you must pick "zcn.bin" from the ZCN package and use it to boot CP/M in RAM;  the PD ROM will make it easy:

    dnc100em -p zcn.bin

## Emulators - mame

Upto around 0.252, the `-cart` option can be used to attach a card image. Following a rewrite of the NC driver this is no longer possible. Instead, to use mame it's easier to target the nc200 and use the `-subtype=ncboot` option and attach a disc image.

## Links

* https://www.ncus.org.uk/
