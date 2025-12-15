# Hardware summary

* CPU: NSC800 @ 3.84MHz

NOTE: This target port is highly experimental, any kind of feedback is welcome, please post your comment in the z88dk.org forum.


# Quick start

    zcc +x07 -create-app program.c

This will create a file named `a.cas` which can be loaded into an emulator.

    zcc +x07 -create-app -Cz--audio program.c

In this case also a wave audio file will be created.


# Emulator hints

The cas file can be loaded and run with:

    CLOAD
    RUN

On exit, a syntax error will be reported.

![](images/platform/x07-emu1.png)





