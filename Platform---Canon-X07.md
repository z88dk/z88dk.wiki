# Hardware summary

* CPU: NSC800 @ 3.84MHz
* SubCPU: Toshiba T6834
* RAM: 8/24kb
* Graphics: 120x32 px
* TexT: 20x4 characters

_Note. Although the NSC800 is z80 compatible, the firmware's interrupt routines use the alternate register set without saving them. At present, this target is treated as an 8080 machine._

## Classic library support (`+x07`)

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
* [x] Hires graphics
* [ ] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [ ] One bit sound  (on the keyboard speaker)
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O (MSXDOS + MSXDOS2)
* [ ] Far heap
* [ ] Interrupts
* [ ] RS232

Note, the optional X-720 interface (with a MC6847) is not yet supported due to a lack of emulator support.


# Quick start

    zcc +x07 -create-app program.c

This will create a file named `a.cas` which can be loaded into an emulator.

    zcc +x07 -create-app -Cz--audio program.c

In this case also a wave audio file will be created.

## Text resolution

By default `--generic-console` uses the native 20x4 text resolution. However, by using the following:

```
int height = 4;
console_ioctl(IOCTL_GENCON_SET_FONT_H,&height);
```

A small 4x4 font will be used resulting in a resolution of 30x8. Note that only printing characters is supported in 4x4 mode - vpeek is not available.

## Maths libraries

Due to this target being treated as an 8080, only DAI32 (`--math-dai32`) and MBF32 (`--math-mbf32`) maths libraries are supported. 

# Emulator hints

The cas file can be loaded and run with:

    CLOAD
    RUN

On exit, a syntax error will be reported.

The cas files load and run in both Mame and Takeda, Mame appears to implement more methods within the T6834 sub-processor.

![](images/platform/x07-emu1.png)





