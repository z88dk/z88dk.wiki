# Hardware summary

* 8085 @ 6? MHz
* 48k RAM
* Memory mapped VTAC5027 / TMS9927 CRTC

## Classic library support (`+alphatp2`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [x] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound 
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232


# Compilation

    zcc +alphatp2 world.c -create-app

The resulting .dsk file can be loaded into MAME and run as follows:

    mame64 alphatp2 -flop1 a.dsk

## CP/M mode

    zcc  +cpm -lm -create-app -subtype=alphatp2 -oPROGRAM program.c

The resulting .imd file can be loaded into CP/M

# Notes


# Links

* [Technical info](http://www.waltroper-aufbruch.de/Archiv/AlphatronicP2.php)
