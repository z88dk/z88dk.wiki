<!-- draft:imported -->

![lvivpc](https://github.com/user-attachments/assets/4436e940-22f5-490f-9569-3f03189d9ec9)

# Lviv/Lvov PK-01 Hardware summary

* MHB 8080A  @ 2.5Mhz
* 48k contiguous RAM
* 16k VRAM giving 256x256 2bpp resolution screen with 4/16 colours

## Classic library support (`+lviv`)

* [x] Native console output
* [x] Native console input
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
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +lviv program.c -create-app

A .lvt file is created suitable for loading into an emulator.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format.

Alternatively for generating a snapshot that can be loaded into Mame:

    zcc +lviv -subtype=snapshot program.c -create-app

# Keyboard

By default the keyboard layout is JCUKEN, should you wish you can switch to
a qwerty keymap with the additional option:

-pragma-redirect:in_keytranstbl=in_keytranstbl_qwerty

# Issues

* Mame seems to have issues loading larger programs
* Text printing is fairly slow

# Links

* [Emu80, an emulator for several 8080-based Soviet computers, including the PK-01](https://emu80.org/)
* [PK-01 Emulator](https://github.com/izhaks/PK01LvovEmulator) [(dead link, archive here)](https://web.archive.org/web/20201215185518/https://github.com/izhaks/PK01LvovEmulator)
* [PK-01 website with games and documentation (in Russian)](http://pc01.lviv.ua/)
* [Aleksey Morozov's PK-01 documentation page (in Russian)](https://alemorf.github.io/retro_computers/computer.html?id=Lvov_PK-01)
