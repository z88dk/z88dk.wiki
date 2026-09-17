<!-- draft:imported -->

#  NorthStar Advantage

## Classic library support (`+cpm -subtype=northstar -lnorthstar`)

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
* [ ] Lores graphics
* [x] Hires graphics (partial support)
* [ ] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [x] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Northstar Advantage is CP/M compatible, so the [same base library](Platform---CPM) can be used.

Library extras include the high resolution graphics support (640x240) and the classic games library (`joystick()`).

### Command Line

    zcc +cpm -subtype=northstar -lnorthstar -create-app program.c
    zcc +cpm -subtype=northstarsd -lnorthstar -create-app program.c
    zcc +cpm -subtype=northstards -lnorthstar -create-app program.c

A .nsi disc image (including a .COM file) will be created as a result.



### Emulator hints

* [XBEAVER emulator](https://www.cccplusplus.co.uk/xbeaver/)
* [ADE advantage emulator](https://jackstrangio.au/advantage_emulator.html)
* [NorthMac emulator for macOS](https://github.com/davetroy/NorthMac/)

## CPMTOOLS

Floppy disk images can be also manipulated with [CPMTOOLS](http://www.moria.de/~michael/cpmtools/).

Here is a known set of "diskdefs" configurations:

SSSD (single sided, single density), SSDD (single sided, double density) and DSDD (double sided, double density)

	# Northstar Micro-Disk System MDS-A1 -  87.5K
	# SSSD 48 tpi 5.25" - 256 x 10
	#
	diskdef ns-sssd
	  seclen 256
	  tracks 35
	  sectrk 10
	  blocksize 1024
	  maxdir 64
	  skew 0
	  boottrk 3
	  os 2.2
	end


	# Northstar Micro-Disk System MDS-A-D 175K
	# SSDD 48 tpi 5.25" - 512 x 10
	#
	diskdef ns-ssdd
		seclen 512
		blocksize 1024
		tracks 35
		maxdir 64
		boottrk 2
		sectrk 10
		skew 5
		os 2.2
	end


	# Northstar Micro-Disk System MDS-A-D 350K
	# DSDD 48 tpi 5.25" - 512 x 10
	#
	diskdef ns-dsdd
	   seclen 512
	   blocksize 2048
	   heads 2
	   tracks 70
	   maxdir 64
	   boottrk 2
	   sectrk 10
	   skew 5
	   os 2.2
	end


	# Northstar XITAN CP/M
	# DSDD 48 tpi 5.25" - 512 x 10
	#
	diskdef ns-xitan
		seclen 512
		blocksize 1024
		tracks 35
		maxdir 32
		boottrk 2
		sectrk 10
		skew 5
		os 2.2
	end

