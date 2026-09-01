<!-- draft:imported -->

#  Visual Technology - Visual 1050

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
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Northstar Advantage is CP/M compatible, so the [same base library](Platform---CPM) can be used.

Library extras include the high resolution graphics support (640x240).

### Command Line

    zcc  +cpm -subtype=northstar -lnorthstar-create-app program.c
    zcc  +cpm -subtype=northstarsd -lnorthstar-create-app program.c
    zcc  +cpm -subtype=northstards -lnorthstar-create-app program.c

A .nsi disc image (including a .COM file) will be created as a result.



### Emulator hints

[XBEAVER emulator](https://www.cccplusplus.co.uk/xbeaver/)
[ADE advantage emulator](https://jackstrangio.au/advantage_emulator.html)


## CPMTOOLS

Floppy disk images can be also manipulated with [CPMTOOLS](http://www.moria.de/~michael/cpmtools/).

Here is a known set of "diskdefs" configurations:


	// Northstar Micro-Disk System MDS-A1 87.5K
	// SSSD 48 tpi 5.25" - 256 x 10
	static disc_spec ns_sssd_spec = {
		 .name = "Northstar SSSD",
		 .sectors_per_track = 10,
		 .tracks = 35,
		 .sides = 1,
		 .sector_size = 256,
		 .gap3_length = 0x2a,   //?
		 .filler_byte = 0xe5,
		 .boottracks = 3,
		 .directory_entries = 64,
		 .alternate_sides = 0,
		 .extent_size = 1024,
		 .byte_size_extents = 1,
		 .first_sector_offset = 0,
		 .has_skew = 0,
	};

	// Northstar Micro-Disk System MDS-A-D 175K
	// SSDD 48 tpi 5.25" - 512 x 10
	static disc_spec ns_ssdd_spec = {
		 .name = "Northstar SSDD",
		 .sectors_per_track = 10,
		 .tracks = 35,
		 .sides = 1,
		 .sector_size = 512,
		 .gap3_length = 0x2a,   //?
		 .filler_byte = 0xe5,
		 .boottracks = 2,
		 .directory_entries = 64,  // Reduce to 32 for Xitan Systems CP/M
		 .alternate_sides = 0,
		 .extent_size = 1024,
		 .byte_size_extents = 1,
		 .first_sector_offset = 0,
		 .has_skew = 1,
		 .skew_track_start = 0,
		 .skew_tab = { 0, 5, 1, 6, 2, 7, 3, 8, 4, 9 },
	};

	// Northstar Micro-Disk System MDS-A-D DS 350K
	// DSDD 48 tpi 5.25" - 512 x 10
	static disc_spec ns_dsdd_spec = {
		 .name = "Northstar DSDD",
		 .sectors_per_track = 10,
		 .tracks = 70,
		 .sides = 2,
		 .sector_size = 512,
		 .gap3_length = 0x2a,   //?
		 .filler_byte = 0xe5,
		 .boottracks = 2,
		 .directory_entries = 64,
		 .alternate_sides = 1,
		 .extent_size = 2048,
		 .byte_size_extents = 1,
		 .first_sector_offset = 0,
		 .has_skew = 1,
		 .skew_track_start = 0,
		 .skew_tab = { 0, 5, 1, 6, 2, 7, 3, 8, 4, 9 },
	};

