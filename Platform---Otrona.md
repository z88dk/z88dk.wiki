<!-- draft:imported -->

#  Otrona Attachè

The Otrona Attachè computers are CP/M compatible, so the [same base library](Platform---CPM) can be used, but extra functionalities are available.

Library extras include the graphics support (320x240).

![Untitled](https://github.com/z88dk/z88dk/assets/10224992/37c32e59-7e01-41f6-b105-07efa4686b36)

### Command Line

    zcc  +cpm -subtype=attache -create-app program.c

A .dsk disc image will be created as a result.

It is also possible to add "-Cz--container=imd" and produce a .imd file

### Keyboard handling

The keyboard click sound can be disabled like this:

`#include <arch/attache.h>`

`kbd_click(0);`

### Emulator hints

Please be aware that [MAME](http://www.mamedev.org/) is not yet working correctly and instabilities may happen.
Later versions (after v0.228) fail booting CP/M at the first attempt. 
To overcame this, after starting the emulator wait for the ROM BIOS message, then press:

right ALT (for a partial keyboard emulation),

F3 (to RESET the emulated system),

(and right ALT again if you need the full keyboard emulation).

The Attachè's CP/M includes a 'VALET' menu which pops up by pressing CTRL-ESC, but the ESC key needs to be remapped on MAME to avoid the operating system to intercept it.

The command line options to boot CP/M and use the created disk image will be something like:

    mame attache -flop1 oattache.td0 -flop2 a.dsk

After the CP/M boot, just enter 'b:app.com' to run the program.

## Links

[Boot disk oattache.td0](http://www.retroarchive.org/maslin/disks/otrona/)

[Technical Manual (July 1983)](https://archive.org/details/bitsavers_otronaOtroanualJul83_10040178/mode/2up)
