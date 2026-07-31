<!-- draft:imported -->

# Research Machines RM-380Z

* Z80 @4Mhz
* 64k RAM (56k TPA)
* 80x24 character based display

## Classic library support (`+cpm -subtype=x820`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [x] Lores graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Far heap 
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +cpm -subtype=rm380z program.c -create-app

Will create a raw disc image suitable for use by CP/M

# Emulator hints

MAME has been recently improved and the video display is now properly emulated.
The systems disk can be virtually inserted by the "disks" menu or at command line level:

    mame rm380z -flop1 380Z_SYS.IMD -flop2 a.imd
