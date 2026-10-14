> [!NOTE]  
> The information here relates to the classic library. Equivalent information for newlib is over [here](CRT)

The classic library supports the use of pragmas to change the behaviour of the program at link time.

Pragmas may be generated automatically by the compiler, inferred from header files, or specified by the user.

An example of a compiler-generated pragma with the classic C library is the scan of `printf` and `scanf` format strings. sccz80, 80cc, and classic zsdcc record the specifiers in string literals and select the handlers to link. This selects the smallest printf that those literals allow.

Pragmas are written to a file (temporary) "zcc_opt.def" as assembler define directives during compilation.  When an executable is generated, the crt is assembled as part of the last step of the compile and after "zcc_opt.def" is complete.  The crt includes the "zcc_opt.def" file and uses the options specified to perform whatever initialization is necessary to implement the options. 

This file is started afresh for each invocation of zcc, so if you are using a single line compilation then you can write pragmas within source files. However, when using a makefile the project is normally split into many source files that are individually compiled to object files, as a result it's recommended that all `#pragma` statements should be located into a single file, say `zpragma.inc` and a linker option added: `-pragma-include:zpragma.inc`.

The pragmas can be supplied on the command line:

* `-pragma-define:NAME=value`

or from within a source file:

* `#pragma define NAME = value`
* `#pragma redirect NAME = value`

## Controlling the memory map

| Option | Description |
|-|-|
| `CRT_ORG_CODE=xxx` | Change the origin of the code. By default the classic library will use an appropriate location, but if targeting a non-standard machine configuration you may wish to change it. |
| `CRT_ORG_BSS=xxx` | Change the location of the start of application RAM. This option only makes sense for ROM compiles. |
| `REGISTER_SP=xxx` | Change the location of the stack pointer. By default the classic library will use an appropriate location, but if targeting a non-standard machine configuration you may wish to change it. Should xxx be positive then sp will be set to that value. If negative then sp will be loaded from abs(xxx) |
| `CRT_HEAP_AMALLOC=nn` | Enable the configuration of the heap by the CRT. This pragma is the equivalent of the traditional `-DAMALLOC` preprocessor directives. Value of `nn` should be `nn=1`: Enable auto-heap size. Use 75% of memory for heap. `nn=3`: Enable auto-heap size. Use 75% of memory for heap. `nn=7`: Enable auto-heap size. Use 25% of memory for heap.|
| `CRT_HEAP_ADDRESS=xxx` | Allows the start of the heap to be overridden. Normally it follows on from the `bss` sections. Note that a `-DAMALLOC` option should still be supplied. |
| `CRT_MAX_HEAP_ADDRESS=xxx` | Explicitly configures the highest heap address. Specifying this option bypasses the 25/50/75% automatic calculation of heap size. The classic library should be setup with sensible defaults however. Note that a `-DAMALLOC` option should still be supplied. |
| `CLIB_MALLOC_HEAP_SIZE=xx` | As an alternative to to the adaptive heap configuration used by the previous 3 pragmas, this pragma will place a heap within the BSS section and initialise it. This option provides compatibility with the newlib heap configuration. Note, since the heap is within BSS, for RAM compilations it will be saved to disc. |
| `CRT_STACK_SIZE=xx` | Another alternative way of configuring the heap. Using this pragma splits the memory between the end of the program and the stack. Allocating `xx` bytes to the stack and the rest to the heap |
| `CLIB_BALLOC_TABLE_SIZE=xx` | Configures the size of the block allocator queue. |
| `CRT_MODEL=1` | Applicable for ROM compiles only. The data section is copied from ROM into RAM after the BSS section on program start. |
| `CRT_MODEL=2` | Applicable for ROM compiles only. The data section is stored compressed in ROM and decompressed into RAM after the BSS section on program start. The compression used is zx7. |
| `CRT_MODEL=3` | Applicable for ROM compiles only. The data section is stored compressed in ROM and decompressed into RAM after the BSS section on program start. The compression used is zx0. zx0 yields better compression results than zx7. |
| `CRT_ORG_BANK_x = nn` | Set the org for a particular bank on targets that support banked memory. The default value allows full use of the bank |

For RAM compilations, the section order is:

* **CODE** (starting at `CRT_ORG_CODE`)
* **RODATA**
* **DATA**
* **BSS**

For ROM compilations, the section order is:

In ROM:

* **CODE** (starting at `CRT_ORG_CODE`)
* **RODATA**

In RAM:

* **BSS** (starting at `CRT_ORG_BSS`)
* **DATA**

## Controlling the farheap

| Option | Default | Target | Detail
|-|-|-|-|
| `CLIB_FARHEAP_BANKS=x` | 0 | +msx, +aquarius, +zx | Configure the number of banks the heap is configured to use. Specify -1 to use all available memory. |
| `CLIB_FARHEAP_FIRST=x` | 0x70 | +msx | Configures the first bank_mapping (out of 256) to assign to the farheap. This allows programs to be built using both `__banked` and farheap features. |
|  `CLIB_FARHEAP_USE_INTERNAL=0/1` | 1 | +sam | Uses internal memory for the farheap. This will provide ~390k of heap on a 512k model.|
|  `CLIB_FARHEAP_USE_EXTERNAL=0/1` | 0 | +sam | Uses external memory for the farheap. If fully expanded, this will provide an additional 4MB of farheap. |

## Controlling the output section names

The following pragmas are available in both sccz80 and zsdcc:

* `#pragma codeseg name`
* `#pragma constseg name`

The following are only available in sccz80 (see [Issue #156](https://github.com/z88dk/z88dk/issues/156))

* `#pragma bssseg name`
* `#pragma dataseg name`
* `#pragma initseg name`

## Startup behaviour

| Option | Description |
|-|-|
| `CRT_INITIALIZE_BSS=0` | Disable zero initialisation of the BSS memory. This can save a small amount of memory with the downside of global variables having unknown values on startup. |
| `CLIB_EXIT_STACK_SIZE=xxx` | The classic library keeps a stack of function pointers registered with `atexit()`, depending on the target this may consume up-to 64 bytes of stack memory. If you don't use atexit() then it's quite safe to add the option `-pragma-define:CLIB_EXIT_STACK_SIZE=0` to disable it. |
| `CRT_ENABLE_STDIO=0` | stdio is enabled by default for all targets. Enabling stdio reserves some memory for the file descriptors (stdout, stdin etc) and also utilises some memory to close all open files when the program exits. If you don't use stdio then this is a waste of memory. If you don't need any conio screen output (for example if you're using the SP1 print routines) then `-pragma-define:fputc_cons=0` will be useful to prevent a screen printer being included. NB. If the only part of stdio that you use is printf(), then you can utilise printk() which will avoid the stdio memory overhead. There are similar functions that bypass stdin for reading keypresses |
| `CLIB_FOPEN_MAX=xx` | Changes the number of FILE structures that are allocated. The default value is 10, for systems without a storage driver this can be reduced to 3 with no ill effects. |
| `CLIB_OPEN_MAX=xx`. | When generating CP/M and MSXDOS1 applications configures the number of FCBs allocated by the program. This defaults to 3. If set to 0, then it's recommended that `-lndos` is added to the command line. |
| `CRT_ENABLE_COMMANDLINE=0` | Disables gathering argc and argv for main on that targets that support command line arguments. When this pragma is supplied, argc=0 and argv=NULL are supplied to the main function. |
| `CRT_COMMANDLINE_REDIRECTION=0` | Disables the file redirection ('<', '>') behaviour when parsing command line arguments.  |
| `CRT_ENABLE_EIDI=n` | Sets whether ei/di will be set on startup and exit. Bit flags 0x01 = insert di on start, 0x02 = insert ei on start, 0x10 = insert di on exit, 0x20 = insert ei on exit |
| `CRT_INTERRUPT_MODE=n` | For 0, 1, 2 the crt will set the corresponding interrupt mode. |
| `CRT_INTERRUPT_MODE_EXIT=n` | For 0, 1, 2 the crt will set the corresponding interrupt mode before performing the exit action. |
| `CRT_ENABLE_RESTART=n` | Non-zero has the crt restart the program on exit; otherwise CRT_ON_EXIT determines exit behaviour.  (on restart any command line will be empty) |
| `CRT_ON_EXIT=n` | Default is 0x10001. Determines behaviour on program exit:  < 0x10000 (jump to this address), 0x10001 = Halt, 0x10002 = Return to caller, 0x10004 = Jump to caller, 0x10008 = Restart program. CRT_ENABLE_RESTART overrides  |
| `CRT_DISABLE_FIRMWARE_ISR=n` | (+cpc, +vg5k) Default is 0. If non-zero disables calling the firmware isr. |
| `CRT_DISABLELOADER=1` | Disable the bank loader for those targets that support banked memory. |

## Screen driver

| Option | Description |
| - | - | 
| `CLIB_DEFAULT_SCREEN_MODE=n` | Sets the startup screen mode, not available for all targets |
| `CLIB_EXIT_SCREEN_MODE=n` | Sets the exit screen mode, not available for all targets |
| `CLIB_DISABLE_MODEx=1` | Disables code for screen mode x - may reduce the size of binary. Not available for all targets. |

## Generic console (VT52) behaviour

| Option | Description |
|-|-|
| `-pragma-redirect:fputc_cons=fputc_cons_generic` or `--generic-console` | If not the default for a target, supply this pragma to enable support for the [Generic Console](Classic-GenericConsole). The following command line alias may prove easier to type: `--generic-console` |
| `-pragma-redirect:CRT_FONT=llll` | On platforms that support it, using this pragma will allow the 8x8 pixel font used by the console to be reconfigured. |
| `-pragma-redirect:CRT_FONT_64=llll` | On platforms that support it, using this pragma will allow the 4x8 pixel font used by the console to be reconfigured. |
| `-pragma-define:CLIB_CONIO_NATIVE_COLOUR=1` | On platforms that support it, using this pragma will disable the mapping that takes place between VT52 colour sequences and the native palette. As a result, all colour parameters will refer to the native palette colour index. |

## Console input

On most targets the classic library will either call the firmware routines, or use appropriate memory locations for reading the keyboard. Sometimes however, this may cause undesirable side effects or simply be too unresponsive. An increasing number of targets support `<input.h>` and the `inkey` methods for reading the keyboard. On targets that support both methods, it's possible to switch between keyboard reading methods.

| Option | Description |
|-|-|
| `-pragma-redirect:fgetc_cons=fgetc_cons_inkey` or `--hardware-keyboard` | Configures the `fgetc_cons()` function to use inkey() method rather than the platform firmware. |
| `-pragma-define:CLIB_FGETC_CONS_DELAY=xxx` | Polling the keyboard via inkey() can be a lot quicker and keys can repeat a lot quicker than usual. Configuring this option defines the number of milliseconds to wait before polling the keyboard. |
| `-pragma-redirect:getk=getk_inkey` | Configures the `getk()` to use the inkey() method rather than the platform firmware. |
| `-pragma-define:CLIB_DISABLE_FGETS_CURSOR=1` | Configures the `fgets_cons()` function to not print it's soft cursor (`_`) - you may need to set this if you're using firmware routines that implement their own cursor (for example on CP/M, MSX). |
| `-pragma-define:CLIB_KBHIT_DELAY=nnn` | Depending on how they are used, the kbhit/getch combination may return the same key in quick succession. This option is useful for slowing down the sequence, particularly on targets where the keyboard routines are `in_Inkey` based. |

## ANSI (vt100) terminal

| Option | Description |
|-|-|
| `-pragma-need=ansiterminal` |  Enable the full VT100 terminal (if available for the target). This is normally configured using the `-clib=ansi` option.  |
| `-pragma-define:ansicolumns=nn` | On targets that support different numbers of columns, this option will allow compile time configuration of the number of columns to be shown on screen. Typical values are: 32, 42, 64 |
| `-pragma-redirect:ansifont=lll` | |
| `-pragma-define:ansifont_is_packed=0` | A font will be automatically configured, but if you wish to change it then you can use this pragma. Unless you have packed the font, then you should also supply the option `-pragma-define:ansifont_is_packed=0` |

## Configuring printf and scanf converters

Both newlib and classic link in only the required converters for printf and scanf. sccz80, 80cc, and classic zsdcc configure those converters from string literals when the source is compiled in the same `zcc` command as the link. A makefile that compiles each file with `zcc -c` still needs the list below in one file, with `-pragma-include:`. Newlib keeps its library mask when the scan already names those converters. When the scan names a float converter that mask omits, the CRT builds `vfprintf` from the library mask OR the scan. An explicit `CLIB_OPT_PRINTF` replaces both. Scanf uses the same rule.

Classic `--math32` sets 32-bit IEEE floats. It does not enable `%f`, `%e`, or `%g` by itself. Classic zsdcc links those converters when a format literal uses them. See [math32](Math32#classic-zsdcc).

    #pragma printf = "<list printf converters here including l or ll for long and longlong>"
    #pragma scanf  = "<list scanf converters here including l or ll for long and longlong>"

Example:

    #pragma printf = "%s %c %u %f"     // enables %s, %c, %u, %f only
    #pragma scanf  = "%s %lx %lld %["  // enables %s, %lx, %lld, %[ only

The converter string content is flexible. You can insert spaces, do away with quotes, include % signs and so on. ”%s%c”, “s c”, ”%0d %llx” are all valid. Digits and flag specifiers (+, -, *) have no effect on the new c library but the classic c library will distinguish between ”%0d” and ”%d” with the latter meaning use the simple %d without any formatting. 

## Configuring rst $XX behaviour

For ROM and RAM targets that generate code starting from address $0000 it is possible to configure the behaviour the z80 restarts at (0x08, 0x10, 0x18, 0x20, 0x28, 0x30), the im1 interrupt service routine at (0x38) and the nmi interrupt service routine at (0x66). 

The default behaviour for the restarts is simply "ret". Either the im1 or the nmi will be hooked to provide a raster interrupt against which handlers can be registered with `add_raster_int()`. However, **suitably setting bits in CRT_ENABLE_RST and CRT_ENABLE_NMI will indicate to the crt that the program will implement one or more of these restarts or isrs.**  Where relevant bits are set, the crt will generate jumps to a user-supplied function implementing the restart or interrupt routine.

| CRT CONFIG OPTION | BITMASK                   | C                      | ASM          | COMMENT                                                                                                                                |
| --- | --- |--- |--- |--- |
| CRT_ENABLE_RST    | 0x02                      | void z80_rst_08h(void) | _z80_rst_08h | User implements rst08h                                                                                                                 |
|                   | 0x04                      | void z80_rst_10h(void) | _z80_rst_10h | User implements rst10h                                                                                                                 |
|                   | 0x08                      | void z80_rst_18h(void) | _z80_rst_18h | User implements rst18h                                                                                                                 |
|                   | 0x10                      | void z80_rst_20h(void) | _z80_rst_20h | User implements rst20h                                                                                                                 |
|                   | 0x20                      | void z80_rst_28h(void) | _z80_rst_28h | User implements rst28h                                                                                                                 |
|                   | 0x40                      | void z80_rst_30h(void) | _z80_rst_30h | User implements rst30h                                                                                                                 |
|                   | 0x80                      | void z80_rst_38h(void) | _z80_rst_38h | User implements rst38h aka the im1 isr.  If used as an im1 isr the user routine must preserve register values and exit with "ei; reti" |
|                   |                           |                        |              |                                                                                                                                        |
| CRT_ENABLE_NMI    | 0x02                      | void z80_nmi(void)     | _z80_nmi     | User implements the nmi isr.  The user routine must preserve register values and exit with "retn".

These **restarts and isrs can be implemented in either C or asm using the function names shown** in the table.  

**SDCC and sccz80 implement a C extension that allows C subroutines to be declared as interrupt service routines.**  The three examples below show how to implement the im1 and nmi isrs along with the generated code using this extension.

| c code                                                                   | output asm                                                                           | comments                         |
|---|---|---|
| `void z80_rst_38h(void) __critical __interrupt(0)  {   ...   }` | _z80_rst_38h:  \\ push used-registers  \\ ...  \\ pop used-registers  \\ ei  \\ reti | im0, im1 or im2                  |
| `void z80_rst_38h(void) __interrupt   {   ...   }`               | _z80_rst_38h:  \\ ei  \\ push used-registers  \\ ...  \\ pop used-registers  \\ reti | im2 with prioritized daisy chain |
| `void z80_nmi(void) __critical __interrupt   {   ...   } `       | _z80_nmi:  \\ push used-registers  \\ ...  \\ pop used-registers  \\ retn            | nmi                              |

**IMPORTANT NOTE:  The compiler generated routines only preserve the main register set and index registers. However the library takes full advantage of the z80 architecture, including the exx set, so if the isr calls a library function that modifies the exx set, the generated code will not preserve those registers. It may be tempting to inline some asm that will push and pop the exx set registers inside the function but this will not work if there are local variables present because this will alter their offsets on the stack without sdcc's knowledge.                                   |
