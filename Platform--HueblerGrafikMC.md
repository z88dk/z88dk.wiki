<!-- draft:imported -->

<img width="304" height="400" alt="hgmc" src="https://github.com/user-attachments/assets/56eacd84-346a-406d-86a8-f68da07f9ebc" /> ![huebler-lines](https://github.com/user-attachments/assets/33f5af4a-6a56-48f1-a037-ca7d5de0ce0f) ![huebler-cubes](https://github.com/user-attachments/assets/0dbffb5a-53fb-4b19-801d-303e76d6139a)

# Hardware summary

* U880 @ 1.5Mhz
* 48k contiguous RAM
* B&W 256x256 pixel display

## Classic library support (`+hgmc`)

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
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

This is a relatively bare-bones machine.

# Compilation

    zcc +hgmc program.c -create-app

This will create a KCC file that can be loaded with the [JKCEmu](http://www.jens-mueller.org/jkcemu/index.html) emulator.

Once loaded, enter the following command to run:

    GO 0000

# Graphics

High-resolution graphics are available at 256x256 pixels.

# Links

* [Technical information](https://hc-ddr.hucki.net/wiki/doku.php/homecomputer/hueblergrafik)
* [JKCEmu - Emulator](http://www.jens-mueller.org/jkcemu/index.html)
* [Original documentation for the Hübler-Grafik-MC](https://archive.org/details/huebler-grafik-mc/)
