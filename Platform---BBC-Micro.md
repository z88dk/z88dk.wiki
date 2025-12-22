#  Amstrad PCW

## Classic library support (`+cpm -subtype=bbc`, `+cpm -subtype=bbctorch`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [ ] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Hires graphics
* [ ] PSG sound (DK'Tronics) (AY)
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The BBC Micro computers are CP/M compatible, so the [same base library](Platform---CPM) can be used.


### Command Line

To create a single side disk image (.SSD) for the Acorn CP/M:

    zcc  +cpm -subtype=bbc -create-app program.c


To create a double side disk image (.DSD) for the Torch CPN:

    zcc  +cpm -subtype=bbctorch -create-app program.c



### Emulator hints

#### BeebEm

[BeebEm](http://www.mkw.me.uk/beebem/) supports the z80 modes.

For the Acorn Z80 a CP/M system disk is required, the Acorn Z80 CPU must be enabled.


Vice versa, the Torch Z80 CPU requires the MCP ROM module, it can be configured manually but a startup script should be available too.
To run the operating system, enter *CPN.


