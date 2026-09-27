<!-- draft:imported -->

# Tandy Radio Shack TRS-80 Model 100

## Hardware summary

* OKI 80C85 @ 2.4Mhz
* 81C55 PIO
* IM6402 UART
* 8...32k contiguous RAM
* 32k system ROM/firmware
* 32k optional ROM for user software

## Compatibility note

The following are supported by this target:

- Kyosei Kyotronic 85 (`-clib=kc85`)
- Olivetti M10 (`-clib=m10`)
- NEC PC-8201 (`-clib=pc8201`)
- TRS-80 Model T200 (`-clib=t200`)
- American TRS-80 Model 100 and Model 102

The Model 102 is simply a slightly slimmed down, modernized, functionally compatible redesign of Model 100.

The following unsupported machines are very similar in hardware and software to M100 were produced:

- European version of Model 100 with different PCB revision

## Classic library support (`+m100`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics (plot / unplot / xor). Pixel scroll helpers: `scrollup_1px`, `scrollup_4px`, `scrollup_6px`
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

## Compilation

### Machine code RAM-based program

    zcc +m100 -subtype=default program.c -create-app

This generates `A.CO` binary to be loaded into and ran from M100 RAM.

.CO file can be loaded into VirtualT emulator through "File > Load file from HD" menu item.

.CO file can be loaded onto real hardware in different ways:
- it can be downloaded from PC to real M100 over RS232 null modem cable and [special software](http://bitchin100.com/wiki/index.php?title=LaddieCon&oldid=2975);
- Alternatively, it can be put onto an external storage device such as [NADSBox](http://www.kenpettit.com/nadsbox.html);
- There's a possibility of generating a BASIC loader from .CO file - this feature exists in VirtualT IDE for machine code development, but it doesn't (?) exist anywhere separately.

Once the program is in memory, enter BASIC and give the following command:

    CLEAR 0,49999

now the program can be loaded, either via the BASIC command `RUNM "A.CO` or by pressing F8 to get back to the menu and choosing it with the cursors.

On the PC-8201, once the program is in memory enter BASIC and give the following commands:

    CLEAR 0,49999
    MENU

You'll return the menu, and you can then select the program with the cursors and it will start.

### Option ROM

    zcc +m100 -subtype=optrom program.c -create-app

This generates `a.rom` binary ROM image to be used as M100 optional ROM.

Graphics (`plot` / `unplot` / `xorplot` and the pixel scroll helpers) work in option ROM as well as in RAM programs.

**Note** Generating an option ROM is only currently supported for the M100 and KC85.

ROM image can be loaded into VirtualT emulator through "Emulation > Option ROM" menu.

ROM image can be put on real hardware by different means:
- it can be used with some memory upgrade options, both obsolete and available, such as [ReMem](http://bitchin100.com/wiki/index.php?title=Remem&oldid=2936) or [REX](http://bitchin100.com/wiki/index.php?title=REX&oldid=3251);
- it can be burned onto some kind of ROM and put into an "option ROM" socket (or into [system ROM adapter](http://bitchin100.com/wiki/index.php?title=M100ROM&oldid=2938)). It most likely will require an adapter PCB as M100 option ROM socket doesn't accept standard 28-pin 32k JEDEC pinout and has its own proprietary pinout.

Once the ROM is attached/loaded, it can be launched from BASIC using: 

    CALL63012

_**NOTE:** Only 320 bytes of RAM space is available directly for DATA and BSS section for option ROM software at the moment.
CODE segment doesn't exist in RAM on this target, therefore space for other sections is not being reserved anymore by the mere presence of the entire program image in RAM. Absolute memory space for DATA and BSS segments would need to be claimed through interaction with OS, which is not implemented yet._
Those 320 bytes are located in ALTLCD area and should not cause any unintended consequences to M100 OS
workings - this area usually keeps the text of TELCOM's previous screen and can be safely overwritten when it's not in use.

## Floating point

The M100 target is 8085. From v2.5, `-lm` links `math32_8085`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8085`). Try it when size or speed matters more than the IEEE format.

# Links

* [Club 100: A Model 100 User Group](http://www.club100.org/)
* [Bitchin100 DocGarden](http://bitchin100.com/wiki/index.php?title=Bitchin100_DocGarden)
* [VirtualT emulator](https://sourceforge.net/projects/virtualt/)
* [CloudT online emulator](http://bitchin100.com/CloudT)

