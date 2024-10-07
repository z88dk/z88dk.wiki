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

`#include <cpm.h>`

`#define attache_kbclick(a) {bios(BIOS_CONOUT,27,0);bios(BIOS_CONOUT,64,0);bios(BIOS_CONOUT,9,0);bios(BIOS_CONOUT,a,0);}`

`attache_kbclick(0);`

This will take effect after the first reboot of the system. From then on, the keyboard sounds will be permanently disabled.

### Emulator hints

Please be aware that [MAME](http://www.mamedev.org/) is not yet working correctly and instabilities may happen.
Later versions seem more stable but may fail booting CP/M. A known good MAME version is 0.228.

The command line options to boot CP/M and use the created disk image will be something like:

    mame attache -flop1 oattache.td0 -flop2 a.dsk

After the CP/M boot, just enter 'b:app.com' to run the program.


## Links

[Boot disk oattache.td0](http://www.retroarchive.org/maslin/disks/otrona/)

[Technical Manual (July 1983)](https://archive.org/details/bitsavers_otronaOtroanualJul83_10040178/mode/2up)