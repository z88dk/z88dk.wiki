<!-- draft:imported -->

## Hardware summary

* Heath H8 : i8080 (not yet supported)
* Heath H89 / Zenith Z89: z80 @ 2Mhz
* H19 display terminal

## Classic library support (`+hdos`, `+cpm -subtype=h89`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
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
* [x] File I/O
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

# Quick start (HDOS)

    zcc +hdos -lm -create-app -pragma-define:CRT_ENABLE_COMMANDLINE=0 -o adva adv_a.c

This command will build either an HDOS disk image: "adva.h8d".  
Alternatively, add "-Cz--container=h17raw" or "-Cz--container=h17" to use hard-sector specific disk containers.

--or--

    zcc +hdos -lm -create-app -pragma-define:CRT_ENABLE_COMMANDLINE=0 -o adva -Cz--abs adv_a.c

This command will build a naked binary file "adva.abs".

## Advanced options

#### Generic console
For a full 80x25 text resolution use "-clib=h19", part of the HDOS filters will be disabled.
The new terminal implementation is closer to the z88dk way to emulate the VT52 than to the original H19 terminal.
The graphics symbols are transparently remapped as follows:

<img width="603" height="719" alt="HDOS_GENCON_1" src="https://github.com/user-attachments/assets/a538d3ce-676f-4e96-9b07-575af0e52c3d" />

<img width="462" height="708" alt="HDOS_GENCON_2" src="https://github.com/user-attachments/assets/2694b935-2b59-4b14-9067-abcf508965a6" />

#### Low resolution graphics

The graphics modes require the Generic Console library to be activated using `--generic-console`, and one of the following parameters:

`-lgfxh19` (160x48)
or
`-lgfxh19alt` (80x72)

In 160x48 mode, the character set is missing the diagonal thick checkered element, so a diagonal line character is used as a compromise.

<img width="616" height="449" alt="hdos_160x50" src="https://github.com/user-attachments/assets/8be16a40-d8b2-478a-b5fd-cf1dd449faad" />

In theory, it should be possible to enable three more lines at the bottom of the screen, so the resolutions would be 160x50 and 80x75, but this has not yet been verified.

#### Command line
Only HDOS v3 supported a way to read the arguments from the user command line prompt, is HDOS 3 is available, add '-startup=3'.
By default an interactive "ARG>" prompt will be presented at program startup, it can be disabled with "-pragma-define:CRT_ENABLE_COMMANDLINE=0", or in the source code with '#pragma output CRT_ENABLE_COMMANDLINE=0'

#### Cursor
The software cursor is probably useless if the standard hardware cursor is enabled.
For console applications it is advisable to use "-pragma-define:CLIB_DISABLE_FGETS_CURSOR=1", or in the source code with '#pragma output CLIB_DISABLE_FGETS_CURSOR=1'

## Hints for emulators

#### js-H89
https://heathkit.garlanger.com/emulator/jsH89/

After starting the emulator, the CP/M boot disk should already be inserted in drive 0:
For drive 1:, first click "Eject Disk" and answer "Cancel" when asked whether to save.
Then select the .h17 CP/M disk file containing your program.
Click "ON" to start the machine, the H: prompt should appear.
Now press B and then Enter to boot the machine. When booting is finished, you will get to the A> prompt where you can change to drive B and run your program.

For using HDOS, restart the emulator by reloading it in your browser.
Eject the CP/M disk from drive 0: and select an HDOS boot disk. For drive 1:, insert the .h17 HDOS disk file containing your program.
Click "ON" to start the machine, the H: prompt should appear.
Press b and Enter, then Space and b, the boot process should now start.
Then you have to enter the system date, use e.g. 01-MAY-99 (you can't enter the current date because of the machine's Y2K problem).
At the HDOS prompt, enter MOUNT SY1:
You can now list the disk contents with DIR SY1:
Start the program with SY1:HELLO if your program is named "hello".

#### H89Emu

#### MAME

Note that the CP/M disc image file cpm22041.IMD from [Don Maslin's archive](http://www.gaby.de/sysdisk.htm) no longer works with the current MAME version (as of 0.287), use an older version like 0.270 instead.

#### Virtual Magnolia Microsystems Z89 computer

http://mms89.durgadas.com/

## Links

https://sebhc.github.io/sebhc/index.html
