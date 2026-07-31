<!-- draft:imported -->

#  Gemini Galaxy

Gemini is a company derived from Nascom. The Galaxy models were as flexible as the S100 computers but had a proprietary BUS. 
They were usually CP/M compatible, so the [same base library](Platform---CPM) can be used, but extra functionalities are available.

## Classic library support (`+gemini`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font 
    * [x] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [x] Lores graphics
* [ ] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O (CP/M)
* [ ] Interrupts
* [ ] RS232

### Command Line

    zcc  +cpm -subtype=gemini -create-app program.c

A disc image will be created in IMD format to be easily run on the xbeaver emulator.

### Graphics support

Graphics are available at a resolution of 160x75

![gemini_adva_lr1](https://user-images.githubusercontent.com/10224992/202873172-3b69622b-894a-4d8b-8a3f-cc70d5ec2788.png)

### Emulator hints

Use the xbeaver emulator.
Edit the .cfg file to include a boot disk image and the z88dk generated one in the second virtual drive. 

