<!-- draft:imported -->

# Специалист - Specialist
![MK_1987_02](https://github.com/user-attachments/assets/988f5d9c-0e0f-4b9d-b3c1-3f67854efffe)
# Hardware summary

* MHB 8080A  @ ~2Mhz
* 36k contiguous RAM
* 12k VRAM giving 384 x 256 resolution

## Classic library support (`+special`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font 
    * [x] UDG support
    * [ ] Paper colour
    * [x] Ink colour (8 bit colour mod)
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

_This target is incomplete_

A Z80 clone existed too, the model name was "Erik"

# Compilation

    zcc +special program.c -create-app

A rks file is created suitable for loading into the Emu80 emulator.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format.

The file can be loaded into Emu80 by issuing the following command:

    R

Select the file to load and wait.

Once loaded, some information will be displayed on screen showing the
start address, end address and checksum. Once that is displayed, start
the program by entering:

    G0000

# Links

* [Emu80](http://emu80.org) - information and emulators
* [Micko's WIP blog](http://micko-wip.blogspot.it/2008_03_01_archive.html)
* [Documentation of the Specialist and its variants](https://www.xn----7sbombne2agmgm0c.xn--p1ai/)
