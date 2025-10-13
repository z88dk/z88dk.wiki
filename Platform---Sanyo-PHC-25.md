# Hardware Summary

The PHC-25 target has been tested and validated on emulators for the Sanyo PHC-25 and the near clone Seiko MAP-1010. CEFUCOM-21 support has not been proven due to the lack of an emulator.

## Sanyo PHC-25

* z80 @ 4Mhz
* MC6847 + 6k VRAM
* 16k RAM 
* AY-3-8910
* 24k ROM
* 2 joystick ports

## Seiko MAP-1010

* z80 @ 4Mhz
* MC6847
* 32k RAM + 6k VRAM
* AY-3-8910
* 24k ROM
* 2 joystick ports

## CEFUCOM-21

This machine has 2 z80 processors, at the moment, only the main CPU is supported which has the following specification:

* z80 @ 4Mhz
* MC6847 + 6k VRAM
* 32k RAM 
* AY-3-8910
* 26k ROM
* 2 joystick ports

Note that the top 4k of the address space is shared with the secondary processor.

## Classic library support (`+phc25`)

* [ ] Native console output
* [ ] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console (enabled by default)
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [x] Lores graphics
* [x] Hires graphics
* [x] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [x] WYZ Player (AY)
    * [x] Vortex tracker (AY)
* [ ] One bit sound
* [x] Inkey driver
* [x] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

# Quick start

    zcc +phc25 -create-app  program.c

A file with the suffix .phc will be created.

The file can be loaded and run with the following commands:

    CLOAD
    RUN

For the Seiko MAP-1010 add the option `-clib=map1010`, for example:

    zcc +phc25 -clib=map1010 -create-app  program.c

For the untested CEFUCOM-21 add the option `-clib=cefucom21`, for example:

    zcc +phc25 -clib=cefucom21 -create-app  program.c

To convert a phc into a .wav for loading into Takeda or Mame, use castool from mame:

    castool convert phc [phc file] [wav output file]



# Screen modes and graphics

The console subsystem for the PHC-25 is completely decoupled from the ROM, this allows z88dk to transparently support multiple screen modes.

Screen modes can be changed using the following code:

    #include <sys/ioctl.h>

    int mode = 1;
    console_ioctl(IOCTL_GENCON_SET_MODE, &mode);

The following modes are supported:

* Mode 0 - 32x16 text, supports coloured block graphics with a resolution of 64x48
* Mode 1 - 256x192, monochrome
* Mode 2 - 128x192, colour

By adding `32` to the mode value the CSS bit will be toggled which permits access to an alternate palette. 

With Mode 1 and Mode 2 you will need to define a [font](Classic-GenericConsole#defining-a-custom-font) that can be used to print on console. Mode 1 and 2 support UDGs of course.

To change the pixel colour you can call `textcolor()` with the desired colour. 

Of course, supporting multiple screen modes does have an overhead, as a result if you don't use either mode 1 or mode 2, then you can exclude their code from being included using the following pragmas: `-pragma-define:CLIB_DISABLE_MODE1=1` and `-pragma-define:CLIB_DISABLE_MODE2=1`

# Notes

* The firmware is completely bypassed by z88dk
* Rudimentary encoding of the binary is performed by appmake to avoid tripping over the phc end of file indicator. This results in the binary size increasing.



# Links

* http://www.phc25.com
* [PHC-25 emulator made by TAGO](http://www.phc25.com/emulateur.htm)
* [Improved version of the TAGO emulator](https://github.com/hitchhikr/phc25), activate "Load/Save Warp Mode" in the system menu
* [MAME emulator](https://www.mamedev.org/)
* [Takeda emulator](https://takeda-toshiya.my.coocan.jp/)
* [Technical information](https://gitlab.com/mokona/phc25_tools/-/blob/main/documentation/phc25-tech-information.md)
* [ROM disassembly](https://github.com/user-attachments/files/22716291/phc25.full.txt)
* http://www.geocities.jp/sanyo_phc_25/ - offline, [archived version](https://web.archive.org/web/20190328121928/http://www.geocities.jp/sanyo_phc_25/)

## Cefucom-21

* [ROM disassembly](https://github.com/ziggurat29/cefucom-21/tree/main)