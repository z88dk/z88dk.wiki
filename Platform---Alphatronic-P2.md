<!-- draft:verified -->

# Hardware summary

## Smoke test (this tree)

| Recipe | Result |
|--------|--------|
| `zcc +alphatp2 -create-app` | **OK** — `.dsk` produced (changelog v2.5 “working”) |
| `zcc +cpm -subtype=alphatp2` | listed in `+cpm` subtypes |

* 8085 @ 6? MHz
* 48k RAM
* Memory mapped VTAC5027 / TMS9927 CRTC

## Classic library support (`+alphatp2`)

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
* [x] Lores graphics (160x72; hooked via classic gfx_narrow; sped-up plot path)
* [ ] Hires graphics
* [ ] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound 
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

# Compilation

    zcc +alphatp2 world.c -create-app

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format. See [Classic Maths Libraries](Classic--Maths-Libraries).

The resulting .dsk file can be loaded into MAME and run as follows:

    mame64 alphatp2 -flop1 a.dsk

Wait until the startup procedure has finished, this takes about ten seconds. Then at the "dot prompt", enter B to boot from the disc.

## CP/M mode

    zcc  +cpm -lm -create-app -subtype=alphatp2 -o PROGRAM program.c

The resulting .imd file can be loaded into CP/M

The CP/M target hasn't (at present) got any target specific functionality (like low-res graphics or virtual joysticks input) - it just generates a disc in the correct format.

# Notes

Some Alphatronic P2 character ROMs seem to have a wrong block graphics character #29. In these ROMs, character #29 is identical to #145, while the #29 block combination is unavailable. This results in a low-res graphics glitch for that particular pixel combination. In MAME, the bios can be selected using the "BIOS selection menu". The systems "caap94-96" and "caap04-06" are affected by this problem, while the Spanish version "p2_es" is not affected. Use this set for correct low-res graphics.

# Links

* [Technical info](https://bitspassats.com/helwie/)
* [CP/M Boot Disc](https://drive.google.com/file/d/1nluXcLicLtxuXAzDrUHxGi-K2T-q8wHX/view?usp=drive_link)
