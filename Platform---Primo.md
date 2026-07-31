<!-- draft:imported -->

# Hardware summary

* U880 @ 2.5Mhz
* 16k RAM (A/B-32), 32k RAM (A/B-48), 48k RAM (A/B/64)
* 256x192 B&W graphics
* Microsoft BASIC in ROM

## Classic library support (`+primo`)

* [x] Native console output
* [ ] Native console input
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
* [x] One bit sound
* [x] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

For co-existence with the firmware, this an IXIY swapped machine so take care when linking extra libraries.

# Compilation

    zcc +primo program.c -create-app

A .ptp file is generated which can be autoloader by the Ultimo emulator pressing ALT-F

For use with mame, a snapshot file can be generated using

    zcc +primo program.c -create-app -subtype=mamepp

# Console driver

This target defaults to using the ROM terminal driver with 6x12 font giving a 42x21 resolution, to switch to using the generic console with a 8x8 font giving 32x24 resolution add the option `--generic-console` to the compile line.

# Keyboard and input

An inkey keyboard handler is supplied supporting concurrent keypresses. At present the keyboard mappings may not be correct.

# Links

* http://primo.homeserver.hu
* [Ultimo emulator](http://primo.homeserver.hu/html/ultimoelozmenyek.html) 
