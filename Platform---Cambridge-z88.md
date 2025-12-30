# Z88 Platform

![](images/platform/z88.jpg)

## Classic library support (`+z88`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [ ] Generic console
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
* [X] One bit sound  (on the keyboard speaker)
* [x] Inkey driver
* [ ] Hardware joystick
* [x] File I/O (MSXDOS + MSXDOS2)
* [x] Far heap
* [ ] Interrupts
* [x] RS232



## Introduction

The z88 operating system, OZ, provides a lot of functionality for programmers which permit multiple applications to co-exist and conserve resources (i.e. memory) as necessary. z88dk aims to hide away a lot of the details and provide a relatively simple solution to developing of applications.

For details of the functionality OZ exposes, it's advisable to read the [Z88 Developer Notes](http://www.worldofspectrum.org/z88forever/dn327/index.htm). The notes describe a lot of detail that is skipped over here.

## Screen handling
  
Due to a combination of factors: the unusual size of the z88 display, the nature of the OZ operating system, displaying text and graphics on the z88 is slightly different to other machines:

* Both text and graphics can be presented at the same time.
* Text isn't displayed on the graphics display.
* Text display is handled using the firmware printer: this provides a large number of useful features with a low memory overhead.
* The graphics section of the screen must be explicitly opened.

The graphics display can be opened using the following code:

     struct window gfx; /* Window structure */

     gfx.graph = 1;
     gfx.width = 255;
     gfx.number = '4';

     /* Open map with width 256 on window #4 */
     window(&gfx);

### 512px wide graphics display

_Yet to be merged_

A 512px wide graphics display can be created with the following code:

     struct window gfx; /* Window structure */

     gfx.graph = 2;
     window(&gfx);


## Maths Library

The z88's floating point routines are supported, to use them, add `-lmz` to the command line when compiling with sccz80.

## BBC Basic Target

By default, z88dk generates binaries that can be LOADed into the BBC Basic application and run. Using this target is the easiest way to get an application up and running on the z88.

### Command Line

	
	zcc +z88 .....

## Z88 Application Target

Z88dk can be used to create a z88 [Applications](z88_applications) that can be run from the Main Menu. Both good, bad and ugly applications can be constructed. When creating applications, the farheap is available.

### Command Line

	zcc +z88 -subtype=app -create-app ...

The output of this command will be a .epr file (suitable for insertion into Emulators) and .63 (.62, .61, .60) files representing the individual banks.

To generate files suitable for Installation with OZ4.5+ and OZ5 use -subtype=installer. Both 4 and 5 installer files will be created, (.app, .apX for OZ4.x and .a5p for OZ5).

## Z88 Packages

_Only useful for OZ3.x and OZ4.0_

Z88dk can create [Packages](z88_packages) (shared libraries) that allow code to be shared between applications. [ZSock](http://www.rst38.org.uk/zsock) was built using this technique to provide TCP/IP services for the z88.

### Command Line

As for applications, i.e.:

    zcc +z88 -create-app -subtype=app app.c

## Z88 Shell Target

The z88 shell is a unix-like shell providing command line file manipulation on the z88. Naturally, z88dk supports generating applications that can be run from the command line.

### Command Line

    zcc +z88 -subtype=z88shell -create-app cmd.c

The above command line will create commands that run under the Forth shell written by Garry Lancaster for OZ3. For the shell built into OZ5 use the following commands:

    zcc +z88 -subtype=z88shell5 -create-app cmd.c


## ZSock Devices

ZSock devices can be compiled with z88dk, these are raw binary blobs that sit at address 8192 and cannot use a stdio resources.

### Command Line

    zcc +z88 -subtype=zsockdev


## z88net library

### Command Line

	
	zcc +z88 -clib=net


### Links

[Compiled Z88dk demos in 'Z88 forever'](http://www.worldofspectrum.org/z88forever/rom-z88dkdemos.html)

[Gunther Strube / Interlogic - z80asm and more](http://www.worldofspectrum.org/z88forever/rom-workbench.html)
