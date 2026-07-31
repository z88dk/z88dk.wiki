<!-- draft:imported -->

# The ‘draw_profile’ byte stream format  
  
## Stream Structure  
> - The stream is a sequence of commands, each optionally followed by parameters (bytes).  
> - Some commands operate in “area mode” (two pass with a stencil); others are simple stroke commands.  
> - The low nibble of a command byte is the dithering level (aka “color”), used by fill/stencil rendering and some optimized stroke paths.  
> - Streams typically end with a 0x00 sentinel.  
  
________________________________________

## Coordinate & Parameter Encoding  
> - Percent scaling: parameters that represent coordinates are single bytes (0–255 percent).  
> - Current point: many commands start drawing from the current position and get only (cx1, cy1) for two point lines.  
  
________________________________________

## Command Set (by high nibble)  
  
#### ‘Wireframe’ commands  
**0x10 — PLOT (x,y,dither)**  
* Opcode: 0x1D..0x10 (high nibble 0x1*, low nibble = dithering 0–15)  
* Params: x (byte), y (byte)  
* Semantics: plot a single point at (x,y) with dithering level = low nibble. Uses fast plot/ unplot when dithering == black/white thresholds (11±). Otherwise, builds a 1 point stencil and renders.  
  
**0x20 — LINETO (x,y,dither)**  
* Opcode: 0x2*  
* Params: x, y  
* Semantics: draw a line from current point to (x,y). Optimized drawto/undrawto paths for pure black/white; otherwise via stencil. Updates current point.  
  
**0x30 — HLINETO (x)**  
* Opcode: 0x3*  
* Params: x only  
* Semantics: horizontal line to x (same y). The interpreter recognizes 0x30 and fetches only X.  
  
**0x40 — VLINETO (y)**  
* Opcode: 0x4*  
* Params: y only  
* Semantics: vertical line to y (same x). The interpreter recognizes 0x40 and fetches only Y.  
  
**0x50 — LINE (x,y,x2,y2,dither)**  
* Opcode: 0x5*  
* Params: x, y, x2, y2  
* Semantics: line segment between two explicit points. Also seeds (cx,cy) from (x,y) so subsequent H/V line behave consistently. Optimized black/white paths, else stencil side.  
________________________________________
  
#### ‘Area’ commands  
**0x80, 0x81 — AREA_INIT / BORDER INIT**
Opcodes:  
* 0x80 → AREA_INIT: initialize stencil (no params).  
* 0x81 → AREA_INITB: activate border mode (two pass: save pointer for border, then fill).  The Z80SVG tool uses it in converting the SVG group start marker.  
Params:  
* 0x80: none  
* 0x81: none (but triggers/toggles a two pass “area mode”)  
  
**0x90 — AREA_PLOT (x,y)**  
* Opcode: 0x90 (low nibble is ignored)  
* Params: x, y  
* Semantics: add a point to the current stencil (starts/follows an area contour).  

**0xA0 — AREA_LINETO (x,y)**  
* Opcode: 0xA0 (low nibble is ignored)  
* Params: x, y  
* Semantics: add a line from the stencil’s current point to (x,y) (area contour building).  
  
**0xB0 — AREA_HLINETO (x)**  
* Opcode: 0xB0 (low nibble is ignored)  
* Params: x  
* Semantics: horizontal edge within the stencil.  
  
**0xC0 — AREA_VLINETO (y)**  
* Opcode: 0xC*0(low nibble is ignored)  
* Params: y  
* Semantics: vertical edge within the stencil.  
  
**0xD0 — AREA_LINE (x1,y1,x2,y2)**  
* Opcode: 0xD0 (low nibble is ignored)  
* Params: x1, y1, x2, y2  
* Semantics: add a full side to the stencil. Also updates (cx,cy) to (x1,y1) to keep H/V behavior consistent.  

**0xF0 — AREA_CLOSE / RENDER**  
* Opcode: 0xF* specifically closes and renders the stencil.  
* Params: none  
* Semantics: render the area using the dithering level in the low nibble (place the intended dither as the low nibble of 0xF?).  
  If dither > 11 the engine first draws a black border (shrink step) and fills with a mid level (see “Dithering / Color Levels” below).  It results in “fat black” borders around filled areas.  
That gives a compact way to signal the “fill level” for the just built area or to finalize a stroke group:  
> * 0 (white) → unplot/undraw/undrawto when possible.  
> * 11 (black) → plot/draw/drawto fast path.  
> * 12..15 on area close → draw black border then fill with an dithered patterns (corresponding to fill values in the 5..8 range).  
  
    Let’s describe a typical stencil area sequence:  
      
    AREA_INIT …  
    AREA_PLOT …  
    AREA_LINETO …  
    AREA_HLINETO …  
    AREA_VLINETO …  
    AREA_CLOSE (here the fill happens)  
      
    During contour construction, while commands like AREA_PLOT, AREA_LINETO, AREA_HLINETO, AREA_VLINETO are processed:  
    * The renderer only stores geometry  
    * The low nibble is ignored  
    * No fill yet (dithering attributes are ignored)  
    * These commands do not set or change fill style.  
________________________________________
  
#### Special commands  
  
**0x00 — END OF STREAM**  
* Opcode: 0x00  
* Params: none  
* Effect: terminates the stream.   
  
**0x82 — REPEAT_COMMAND**  
* Opcode: 0x82  
* Params: count (byte), then the command byte to repeat followed by its parameters  
* Effect: repeat cmd count times.  
  
> Applies to:  
> LINETO …  
> HLINETO …  
> VLINETO …  
> AREA_LINETO …  
> AREA_HLINETO …  
> AREA_VLINETO …  
>   
> It is never used for:  
> AREA_INIT  
> AREA_CLOSE  
> PLOT  
  ________________________________________

