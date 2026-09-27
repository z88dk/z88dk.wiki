<!-- draft:imported -->

# Lambda 8300 / Power 3000

![](images/platform/lambda.jpg)

The Lambda 8300 is an improved chinese clone of the [ZX81](Platform---Sinclair-ZX81).

This same product was probably always made in Hong Kong and sold locally and around the world with several different names:

 - Lambda 8300  (Hong Kong, United Kingdom, Sweden, Norway, Denmark)

 - PC 2000   (Scandinavia)

 - (Your Computer) PC 8300 (China, United States, Canada)

 - IQ 8300   (Germany)

 - DEF 3000  (France)

 - Your Computer Basic 2000 / 3000  (Norway, Sweden, Finland,France, Germany)

 - Marathon 32K  (Norway, Denmark)

 - Tonel PC (Italy, Germany)

 - Unisonic Futura 8300 (USA)

 - PC-81 Personal Computer (China)

 - Polybrain P118 (New Zealand)

 - Creon Electronics (Enterprises?) Power 3000 (Hong Kong, Germany, Denmark, Canada)

 - (*) CAC-3 (China)

 - (*) NF300 jiaoXueDianNao (China)

(*) = different ROM, use '-subtype=cac3'

# Quick start

     zcc  +lambda -lm -create-app program.c

--or--

     zcc +lambda -lmz -create-app program.c

Add -subtype=cac3 if you have a CAC-3 or NF300, or -subtype=mono if your lambda has an old ROM  (no INK, PAPER and BORDER commands) .

`-lm` links `genmath_zx81`. The Lambda has the same ROM interrupt as the ZX81, and that interrupt does not save AF', so math32 cannot be used. `-lmz` links the ROM library `mlambda_tiny`. `-lmlambda` is the larger named ROM library. ROM maths is smaller, slower, and less accurate. Subtypes that need their own ROM entry points use `-lmlambdav1` or `-lmcac3`.

# Compiler hints

The programs will work in SLOW mode by default; to run your program in FAST mode, the "-subtype=fast" flag is required.  By default the compiler inserts new interrupt handlers, protecting the registers needed by the z88dk programs while the screen is being refreshed; the FAST mode does not require such handler, so the output program gets slightly smaller.

![](images/platform/lambda-example.gif)

### Uncommon ROM versions and subtype options

- '-subtype=fast' as on the ZX81 forces a simplified library working in FAST mode.  The video display won't will visible only when the program stops running and in some specific INPUT condition.

- '-subtype=mono/monofast' (-lmlambdav1) this will create a program valid for the older ROM version (the one lacking color commands).  The z88dk programs dealing with color should still work correctly if a color expansion is installed.

- '-subtype=cac3/cac3fast' (-mlambdav3) this will create a program compatible with the CAC-3 and NF300 clones, the resulting program won't work on other models.

### Startup modes

Using directly the startup modes is not normally necessary: the -subtype=____ and -clib=____ do it transparently; for advanced developers it may be useful to know that the same 'zx81_crt0.asm' is used also for the LAMBDA, when values > 100.

### Links

[Historien bag Lambda computeren (DK)](http://www.2kb.dk/lambda_historie.html)

[Booting the lambda ROM on a ZX81 clone](http://blog.tynemouthsoftware.co.uk/2019/12/a-minstrel-3-based-clone-of-the-lambda-8300-ZX81-clone.html)

