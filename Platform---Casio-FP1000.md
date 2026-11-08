# Hardware summary

* Z80 @ 4 Mhz + uPD7801G @ 2MHz
* 64k RAM, 36k ROM + ~12k sub cpu ROM
* VDP: HD46505 (m6845 clone), 48K VRAM total via the uPD7801G 

## Classic library support (`+fp1100`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font 
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [x] Lores graphics
* [x] Hires graphics
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +fp1100 world.c -create-app

This will create a .d88 image that's suitable for loading into FD1 of the Takeda emulator. Insert the disc, reset the machine and your app will boot.

`-subtype=allram` starts at address 0. The stack is at `0xfff0`. The console has 25 rows. The program halts on exit. This build has an inkey driver.

`fp1100_disk_read` and `fp1100_disk_write` are in `<arch/fp1100.h>`. They read and write 256-byte sectors on the floppy pack. A call returns 0, or 1 to 5 on an error.

# Generic console modes

* Mode 0 = 40x24 text, 320x200 graphics
* Mode 1 = 80x24 text, 640x200 graphics
* Mode 2 = 40x24 text, 80x48 graphics
* Mode 3 = 80x24 text, 160x48 graphics

# Screenshots

![](images/platform/fp1100_gencon.png)
![](images/platform/fp1100_hires.png)

# Limitations

* The default build copies the ROM into RAM. The program starts at `$b000` and is about 20k.
* Anything graphical has to go via the sub cpu. Communication with it is a little slow so displaying anything on screen is sluggish. 
* The SubCPU can sometimes get confused when rapidly printing to the same screen location. As a workaround, print elsewhere on the screen - see [DStar](https://github.com/z88dk/z88dk/blob/master/examples/console/dstar_gencon.c#L669) for a workaround

# CP/M

No specific libraries are at the moment available for the Casio FP-1100. A disc image suitable for use with an emulator can be produced using the `-subtype=fp1100` option:

    zcc +cpm -subtype=fp1100 program.c -create-app

## CPM Tools

A disc definition for CPMtools is provided below:

    # Casio FP-1100
    diskdef fp1100
      seclen 256
      cylinders 40
      sectrk 16
      heads 2
      blocksize 2048
      maxdir 128
      boottrk 4
      os 2.2
    end

# Links

* [Takeda Emulator](http://takeda-toshiya.my.coocan.jp/fp1100/)
