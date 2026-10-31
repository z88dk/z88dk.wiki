![](images/platform/msx.jpg)

## Hardware summary

* CPU: z80 or r800
* RAM: 16k -> 4MB
* ROM: 16k -> 4MB
* Audio: AY and others
* Video: TMS99x8, V9958, V9990

## Classic library support (`+msx`)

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
    * [x] Arkos2 Player (AY)
    * [x] WYZ Player (AY)
    * [x] Vortex tracker (AY)
* [X] One bit sound  (on the keyboard speaker)
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O (MSXDOS + MSXDOS2)
* [x] Far heap
* [x] Interrupts
* [ ] RS232

## Quick start

    zcc +msx -create-app adv_a.c

This will generate two files, `a.bin` (a pure binary block to be run at $9c40, sometimes requiring extra data blocks) and `a.cas`, a fully packaged binary tape image suitable for the MSX emulators.

    zcc +msx -create-app -subtype=wav adv_a.c

This will create also 'a.wav', ready to be transferred on a tape.

For the above examples the BASIC command is  BLOAD "CAS:",R

    zcc +msx -subtype=msxdos -oadva.com -lm adv_a.c -create-app

This will generate a file, `adva.img` which is a floppy image suitable for writing to a physical floppy or inserting into an emulator. It will contain a file `adva.com` which can be executed.

To use MSXDOS2 APIs, the `-subtype=` can be changed:

    zcc +msx -subtype=msxdos2 -oadva.com -lm adv_a.c -create-app

To create a ROM image:

    zcc +msx -subtype=rom -lm adv_a.c -create-app

Will create a 16k or 32k ROM image (depending on program size) which can burned to ROM or used in an emulator. 

## BLOAD files

The default output for mat is suitable for loading into BASIC using the `BLOAD` command.

It can be convenient to generate a floppy disc image containing a `BLOAD` binary. This can be achieved using the `-subtype=disk` 
*  compile the adv_a game

        zcc +msx -create-app -subtype=disk adv_a.c

It generates three files, a.bin, (pure binary file) and a.msx (binary file with some header information) as well as an a.img which is a MSX-DOS format disc image.

The file can be loaded from MSX-BASIC with the command:

	bload "a.msx",r

The compilation line given above doesn't provide any file io for applications. To enable file io, use one of the following lines:

        zcc +msx -create-app -subtype=diskio --msxdos1 adv_a.c
        zcc +msx -create-app -subtype=diskio --msxdos2 adv_a.c

Note that when using the MSXDOS2 API, DOS can not access data within bank2 (0x4000-0x7fff). Although MSXDOS1 itself has the same restriction, z88dk's support removes this limitation.

### 16K model

To run on a 16K machine, you need to move the code origin to the upper half.
'-zorg=49200' should be a good option for you zcc command line.  Any working address for the 16k model will still work on the 32k models.

## ROM image

The generate a ROM add the option `-subtype=rom`.

Under some condition, if lots of preset data is provided, an option permits to compress the default values before storing them in the ROM: -pragma-define:CRT_MODEL=2

#### MegaROM support

MegaROMs can be created using z88dk using `-subtype=rom`. z88dk applies the following memory
organisation:

```
- 0x4000 - 0x7fff = Fixed area, will contain crt0, z88dk library routines
- 0x8000 - 0xbfff = Paged area, treated as 16k chunks
- 0xc000 - 0xffff = RAM
```

Logically z88dk treats the memory map as being 16kb pages, transparently handling the fact that the ROM mapper may actually be an 8k mapper.

To place functions into banks, you should use the `#pragma bank NN` directive, where NN is a decimal number between 1 and 255. 

There is no default MegaROM mapper configured, to enable one, one of the following options need to be supplied to the zcc command line:

- `-pragma-define:MAPPER_ASCII16` - Enables the ASCII16 mapper
- `-pragma-define:MAPPER_ASCII8` - Enables the ASCII8 mapper
- `-pragma-define:MAPPER_KONAMI` - Enables the Konami without SCC mapper

From a C usage perspective there's no difference between the various mappers. Different mappers may be cheaper to build in hardware, or support more memory.

A simple example project is contained within `z88dk/examples/banked` - this example also works on several other z88dk targets.

## MSXDOS support

z88dk provides MSXDOS1 (using CP/M bdos calls) and MSXDOS2 (using MSXDOS2 API calls) libraries for accessing files on disc.

        zcc +msx -create-app -subtype=msxdos adv_a.c

Will create a .img file containing a binary that uses BDOS calls to access files.

        zcc +msx -create-app -subtype=msxdos2 adv_a.c

Creates a .img containing a binary that uses MSXDOS2 API calls. Additional functionality such as `mkdir()`, `chdir()` is available when compiling with the msxdos2 subtype.

Additional files can be added to the disc using the option `-Cz--add-file=hostfile` for example `-Cz--add-file=MU.COM` will copy MU.COM to the disc. If you wish the name of the file to be changed, then this form can be used: `-Cz--add-file=hostfile:msxfile`

### MSXDOS2 banking

Support for creating banked programs that run under MSXDOS2 is available. This feature is experimental and may be rewritten in the future. 

        zcc +msx -create-app -subtype=msxdos2 -pragma-define:CRT_DISABLELOADER=0 [files]

The memory organisation is assumed to be as follows:

```
- 0x0100 - 0x7fff = Fixed area, will contain crt0, z88dk library routines
- 0x8000 - 0xbfff = Paged area, treated as 16k chunks
- 0xc000 - 0xffff = BDOS/BIOS, stack etc
```

To place functions into banks, you should use the `#pragma bank NN` directive, where NN is a decimal number between 1 and 255. Since RAM is allocated you can also place data and bss inside
the bank using the following additional directives:

    #pragma bssseg BSS_nn
    #pragma dataseg DATA_nn

### MSXDOS2 far heap support

In addition to statically placing data using the MSXDOS2 memory mapper, dynamic allocation (malloc) is also supported. The following pragmas configure the bheaviour.

| Option | Default | Detail
|-|-|-|
| `CLIB_FARHEAP_BANKS=x` | 0 | Configure the number of banks the heap is configured to use. Specify -1 to use all available memory. 0 = disable |
| `CLIB_FARHEAP_FIRST=x` | 0x70 | Configures the first bank_mapping (out of 256) to assign to the farheap. This allows programs to be built using both `__banked` and farheap features. |

Theoretically the `MU.COM` utility that implements an MSXDOS2 memory mapper for MSXDOS1 and MSX2 machines is also supported

## Library support

### ASMLIB

ASMLIB is a library created by Konamiman to access MSX BIOS routines, MSX-DOS functions and UNAPI implementations, but can be used to execute any arbitrary assembler code. More information is available at [ASMLIB](ASMLIB)

### The TMS9918a library

z88dk provides a [TMS9918a](Classic-TMS9918) library that allows hardware access to the VDP chip. All graphical functionality supplied by z88dk uses these functions and such is hardware independent.

### MSX2 Support

In addition to the MSXDOS2 library, an additional library `-lmsx2` provides support for new screen modes and makes use of VDP commands to accelerate drawing and scrolling.

### The VT/ANSI console driver

The ANSI driver provides a VT100 emulation, accepting escape codes that are compatible across the platforms that support the ANSI driver and of course unix terminals.
The conio.h variant provided by z88dk is tightly interconnected to this driver and provides useful extra features like cursor positioning and detection of the current txt resolution.

#### How to change the font size in the VT/ANSI emulation library

The selection of columns is now a link time option, for example with ansi test you can compile as follows:

    zcc +msx ansitest.c -create-app -lndos -pragma-need=ansiterminal -pragma-define:ansicolumns=64

Valid columns are:

     24, 28, 32, 36, 40, 42, 51, 64, 80, 85, 128

#### How to change the font that is used

On the MSX you can switch to the ROM font by specifying the following options to the compile line:

    -pragma-define:ansifont=7359 -pragma-define:ansifont_is_packed=0 -pragma-define:ansicolumns=32

### Keyboard handling

z88dk relies on the firmware to implement keyboard reading, to disable the click emitted when a key is pressed add the following pragma: `-pragma-define:CLIB_FIRMWARE_KEYBOARD_CLICK=0`.

### Mouse

`in_MouseMSXInit` takes connector 1, connector 2, or 0 for both. It returns the connector that answered, or 0 when no mouse is present. `in_MouseMSX` adds the movement to a stored position. With no mouse, that call returns no buttons and leaves the position.

## External Links

*  [Como programar para o MSX usando a linguagem C](http://fernando-aires.blogspot.it/2012/05/como-programar-para-o-msx-usando.html)

*  [MSX用クロス開発のすすめ（z88dk）, cross-development Recommendations for MSX and z88dk (Japanese)](http://juangotoh.hatenablog.com/entry/2015/10/29/231107)

*  [MSX Info pages](http://msx.hansotten.com/), maintained by Hans Otten

*  [MSX Assembly page](http://map.grauw.nl/), maintained by Laurens Holst (AKA "Grauw")
