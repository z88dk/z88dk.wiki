<!-- draft:imported -->

# Вектор-06Ц - Vector-06C Hardware summary

* MHB 8080A  @ ~3Mhz. Some boards accept a KR580VM1 upgrade. The `+vector06c` target is still 8080. See [KR580VM1](kr580vm1).
* 64k contiguous RAM
* 32k VRAM giving 256x256 resolution screen with 16 colours.

## Classic library support (`+vector06c`)

* [ ] Native console output
* [ ] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font 
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [x] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

# Compilation

    zcc +vector06c program.c -create-app

A rom file is created suitable for loading into the Virtual Vector emulator.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format. The CP/M subtype `+cpm -clib=8080 -subtype=vector06c` uses the same libraries.

## Bootable disc

A bootable disc for programs up to around 20k can be created with:

    zcc +vector06c program.c -subtype=disk -create-app

Insert the disc, wait for the blocks to appear on screen and then press F12 to start the program.

# Links

* [Virtual Vector](http://sensi.org/~svo/virtualvector/)
* [Emu80, an emulator for several 8080-based Soviet computers, including the Vector-06C](https://emu80.org/)
* [Software](http://sensi.org/scalar/categories/) - downloads including CP/M
