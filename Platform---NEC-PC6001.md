![](images/platform/pc6001c.gif)

# Hardware Summary

* NEC µPD780 (Z80 Clone) @ 3.8 Mhz
* MC6847 (PC-6001,Trek) or extended clones (Other models)
* 16/32k RAM
* AY-3-8910
* Variable amounts of ROM + chargen ROM
* 2 joystick ports

The Japanese series of PC-6001 computers includes the following systems:

* NEC Trek
* PC-6001
* PC-6001 MK II (see "PC-6001 mkII" below)
* PC-6601

## Classic library support (`+pc6001`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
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
    * [ ] Vortex tracker (AY)
* [ ] One bit sound
* [ ] Inkey driver
* [x] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Quick start

    zcc +pc6001 -create-app program.c

-- or --

    zcc +pc6001 -clib=ansi -subtype=32k -oprogram -create-app program.c

The following "subtype" options are supported:

    (no parameter) or 16k  ->  N60 BASIC (16K)
    32k                    ->  N60 BASIC (32K)
    n60m                   ->  N60m BASIC (32K)
    rom                    ->  Cartridge, max 16K, not all the libraries will work

Except for ROM mode, a file named 'a' will be created.

Alternatively an audio file can be created:

    zcc +pc6001 -create-app -lm -Cz--audio program.c

-- or --

    zcc +pc6001 -create-app -lm -Cz--audio -Cz--fast program.c

The resulting .wav file could be loaded into the real hardware.

To load the program do the following:

	- Answer '2' to the "How Many Pages ?" question (mandatory for 32K modes).
	- Load the 'program.cas' file (can be renamed to 'program.p6' if your emulator requires it).
	- Issue the 'cload' BASIC statement.
	- Issue the 'run' command: the machine code block will be loaded and run.
	
If your program terminates and you wish to run it again, you can change the BASIC program line by modifying the two last digits of the location for EXEC from '0F' to '37.

This wil bypass the loader and enter in the program directly.

# Creating a ROM

The machines support a 16k ROM slot. Particularly when targeting the 16k models, creating a ROM cartridge can allow use of a high resolution screen.

The -subtype=rom option supports extra options to pass to appmake:

To produce a file in Intel Hex format (cannot be mixed with chipsize):
`-Cz--ihex` 

To fill the whole ROM file
`-Cz"--romsize 16384"`

To split the ROM file in two smaller ones, etc..
`-Cz"--romsize 16384 --chipsize 8192"`

# PC-6001 mkII (`-clib=mk2`, `-subtype=mk2disc`)

The mkII has a 320x200 screen with four pens. The `mk2` library gives it a 40x25 text console and pixel graphics. It also gives disc access and overlay loading.

| What you want | Command | What you get |
|---------------|---------|--------------|
| Boot disc | `zcc +pc6001 -subtype=mk2disc -create-app program.c` | A bootable `.d88` disc image |
| Cartridge | `zcc +pc6001 -subtype=rom -clib=mk2 -create-app program.c` | A ROM file (see "Creating a ROM") |

## Boot disc

The disc has 40 tracks of 16 sectors of 256 bytes. Only the first side is used (the PC-6031 drive has one side). The mkII ROM reads the boot sector and runs it. The boot sector loads your program to address $0000 and the machine runs with all RAM (no ROM). The program is on tracks 1 onward. Overlays follow it. Each overlay starts at the beginning of a track.

## Screen

The 320x200 screen is mode 3 of the console. The console has 40x25 cells of 8x8 pixels. Each cell has a glyph in the ink pen on the paper pen. The library supports inverse, a custom font, UDGs, ink and paper colours, and the pixel functions (`plot`, `unplot`, `xorpixel`, `point`).

To choose the colour set of the four pens, define the set number. The default is set 4 (green, yellow, blue, red):

    -pragma-define:CRT_PC6001MK2_COLOURSET=n

To keep the mode-set code out of a cartridge program, use `-pragma-define:CRT_PC6001MK2_NO_MODE=1`.

## Disc and overlays

Include `<arch/pc6001mk2.h>`. These functions link only with the boot disc subtype:

    int pc6001mk2_disk_read(uint8_t track, uint8_t sector, uint8_t count, void *dest);
    int pc6001mk2_disk_write(uint8_t track, uint8_t sector, uint8_t count, const void *src);
    int pc6001mk2_overlay_load(uint8_t n);
    int pc6001mk2_data_track(void);

* `pc6001mk2_disk_read()` and `pc6001mk2_disk_write()` transfer up to the end of the track. They return 0, or 255 for an error.
* `pc6001mk2_data_track()` returns the first track after the program and the overlays. The tracks from there to track 39 are free for your data.
* Overlays are the linker sections `OVERLAY_0` to `OVERLAY_7`. Put them at one address with your own memory map (`-pragma-define:MMAP=-1` and an `mmap.inc`). Set the number of overlays with `-pragma-define:CRT_PC6001MK2_OVERLAYS=n`. `pc6001mk2_overlay_load(n)` reads overlay n into its window.

## Keyboard

`getk()` and `fgetc_cons()` work on both subtypes. On the boot disc the library reads the keyboard itself, because the ROM is not present. On a cartridge it calls the ROM routine.

# Screen modes and graphics

The console subsystem for the PC6001 is completely decoupled from the ROM, this allows z88dk to transparently support multiple screen modes.

Screen modes can be changed using the following code:

    #include <sys/ioctl.h>

    int mode = 1;
    console_ioctl(IOCTL_GENCON_SET_MODE, &mode);

The following modes are supported:

* Mode 0 - 32x16 text, supports coloured block graphics with a resolution of 64x48
* Mode 1 - 256x192, monochrome
* Mode 2 - 128x192, colour

With Mode 1 and Mode 2 you will need to define a [font](Classic-GenericConsole#defining-a-custom-font) that can be used to print on console. Mode 1 and 2 support UDGs of course.

To change the pixel colour you can call `textcolor()` with the desired colour.

Of course, supported multiple screen modes does have an overhead, as a result if you don't use either mode 1 or mode2, then you can exclude their code from being included using the following pragmas: `-pragma-define:CLIB_DISABLE_MODE0=1` and `-pragma-define:CLIB_DISABLE_MODE1=1`
	
# Input

The keyboard doesn’t support simultaneous keypresses and can sometimes lag. As a result if you’re writing games then it’s best to use the joystick() function call. 

# Emulator Hints

* "Virtual NEC Trek" is good and easy to use.
* As is the Takeda emulator
* IP6WIN: If in trouble (japanese characters being typed), press F6.
* Some emulator (and the untested P6DatRec tool) need the '.cas' file to be renamed to '.p6'
	
