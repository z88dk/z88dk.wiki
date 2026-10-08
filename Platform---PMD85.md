![Pmd_85-1](https://github.com/user-attachments/assets/eb6e7a51-b811-4874-b3c3-9054bb8014ff)
# Hardware summary

* MHB 8080A  @ 2.048Mhz
* 32k contiguous RAM
* 16k VRAM giving 288x256 resolution screen.

## Classic library support (`+pmd85`)

* [ ] Native console output
* [ ] Native console input
* [ ] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font 
    * [x] UDG support
    * [ ] Paper colour
    * [x] Ink colour (Color and Color Ace models only)
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics (only plot)
* [ ] PSG sound
* [ ] One bit sound
* [x] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

# Compilation

    zcc +pmd85 program.c -create-app

A .ptp file will be generated suitable for loading into Mame or PMD85 emulator.

From v2.5, `-lm` links `math32_8080`. This CPU had no default float library before v2.5. `--math-mbf32` selects Microsoft 32-bit (`mbf32_8080`). Try it when size or speed matters more than the IEEE format.

# Keyboard and input

An inkey keyboard handler is supplied supporting concurrent keypresses. At present the keyboard mappings may not be correct: in particular cursor keys.

# PMD85 display

## Font support

The character cell on the PMD85 is natively 6 pixels wide and 8 pixels high. The generic console display routine will take the left-most 6 pixels within an 8x8 font to display on screen. The following fonts within z88dk work well:

- font_8x8_einstein_system
- font_8x8_msx_system
- font_8x8_sam_system
- font_8x8_pmd85_system

Being only six pixels wide, these fonts are not appropriate for bold text output. However, the MSX font can at least display bold number digits without them being cropped at their right edge.

## Graphics support

The standard z88dk graphics library makes extensive use of z80 features. The PMD85 is built using an 8080 compatible processor, so not all of the library is available at present. However the low-level plot/xorplot/unplot/pointxy operations, some graphics primitives and monochrome sprites are available.

## Colour support

The `textcolor()` operation maps the named colour correctly for PMD85 models with Color or ColorAce modification. On the "Color" model with its limited palette, the unavailable colours are dithered using the four available ones.

There are four different PMD85 screen output variants:
- "White only"
- "Standard with lower bright or blinking"
- "Color" (Green / Red / Blue / Magenta)
- "ColorAce"

You can select the model in the PMD 85 Emulator in Settings -> Change Model -> Screen -> Color View.

Be aware that textcolor() calls that set the colour on a Color or ColorAce model will have unwanted effects on the "Standard with lower bright or blinking" model. 

# Emulator hints

In the PMD 85 emulator, open the created .ptp tape file ("File" menu -> "Open File").

First enter...

`MGLD 00`

...and press the green Play button in the Tape window (make sure that the yellow "Flash load" button is activated). Then enter...

`JUMP 0000`

to run the program.

# Links

* PMD85 Emulator and docs: https://pmd85.borik.net/wiki/Emulator
