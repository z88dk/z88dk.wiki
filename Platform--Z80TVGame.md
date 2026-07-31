<!-- draft:imported -->

![Z80 TV Game](https://github.com/user-attachments/assets/19843f6d-1cd1-499b-9639-6a829745868d)

# Hardware summary

* Z80 @ 4 Mhz
* 16k RAM, 8k VRAM
* 32k cartridge support
* Single 2-button joystick. Second joystick supported on "z80tvgame2"
* 1 bit sound
* Custom B&W graphics 

## Classic library support (`+z80tvgame`)

* [ ] Native console output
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
* [ ] Inkey driver
* [x] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

# Compilation

    zcc +z80tvgame file.c -create-app

A .rom file is created suitable for loading into an emulator.

# Background

This target is a homebrew console designed and built by Mr Isizu in 1987.

# Links

* [Takeda Emulator](http://takeda-toshiya.my.coocan.jp/z80tvgame/index.html)
* [Specifications (by creator)](http://w01.tp1.jp/~a571632211/z80tvgame/index.html)
* [Z80tvgame2](https://alex-j-lowry.github.io/z80tvg2.html)
* [vdmgr: Multi-system emulator with Z80 TV Game support](http://vdmgr.g2.xrea.com/system_z80tvgame.html)
* [PCB version of the Z80 TV Game with VGA output](https://github.com/inufuto/Z80TVGA/tree/main)
* [PCB version of the Z80 TV Game with plug-in cartridges](https://alex-j-lowry.github.io/z80tvg.html)
