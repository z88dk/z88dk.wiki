<!-- draft:imported -->

# Peters Plus Sprinter

## Hardware summary

## Classic library support (`+pps`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [ ] Hires graphics (partial support)
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

# Quick start

    zcc +pps -o adventure.exe adv_a.c

-- or --

    zcc +pps -clib=ansi -o adventure.exe adv_a.c

# Emulator notes

The port has been developed on the Sprinter emulator:

http://nixbit.com/software/sprint-may-24-review/

Updated version of the emulator that can be compiled with 64 bit and works on MacOS:

https://github.com/suborb/sprint

To run a compiled application, copy the .exe file to a local directory and run `./sprint [exe file]`

#  Documentation 

https://web.archive.org/web/20030115075023/http://www.petersplus.com/sprinter/dsslist.htm

