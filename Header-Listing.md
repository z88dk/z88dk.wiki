<!-- draft:imported -->

* [[Header-Files|adt.h]] - a collection of container classes modelled on C++ STL
    * [[Header-Files|adt/b_array.h]] - array of bytes
    * [[Header-Files|adt/b_vector.h]] - vector of bytes
    * [[Header-Files|adt/ba_priority_queue.h]] - priority queue of bytes built on b_array
    * [[Header-Files|adt/ba_stack.h]] - stack of bytes built on b_array
    * [[Header-Files|adt/bv_priority_queue.h]] - priority queue of bytes built on b_vector
    * [[Header-Files|adt/bv_stack.h]] - stack of bytes built on b_vector
    * [[Header-Files|adt/p_forward_list.h]] - singly linked list of objects
    * [[Header-Files|adt/p_forward_list_alt.h]] - singly linked list of objects with O(1) tail
    * [[Header-Files|adt/p_list.h]] - doubly linked list of objects
    * [[Header-Files|adt/p_queue.h]] - queue of objects built on p_forward_list_alt
    * [[Header-Files|adt/p_stack.h]] - stack of objects built on p_forward_list
    * [[Header-Files|adt/w_array.h]] - array of words
    * [[Header-Files|adt/w_vector.h]] - vector of words
    * [[Header-Files|adt/wa_priority_queue.h]] - priority queue of words built on w_array
    * [[Header-Files|adt/wa_stack.h]] - stack of words built on w_array
    * [[Header-Files|adt/wv_priority_queue.h]] - priority queue of words built on w_vector
    * [[Header-Files|adt/wv_stack.h]] - stack of words built on w_vector
  * [[Header-Files|alloc.h]] - a collection of memory allocators
    * [[Header-Files|alloc/balloc.h]] - fixed size block allocator
    * [[Header-Files|alloc/malloc.h]] - variable size allocation out of fixed size heap
    * [[Header-Files|alloc/obstack.h]] - variable size allocation in stack order
  * [[Header-Files|arch.h]] - platform specific functions
    * [[Header-Files|arch/cpm.h]] - cp/m specific functions
    * [[Header-Files|arch/zx.h]] - zx spectrum specific functions (arch/spectrum.h continues to work)
      * [[Header-Files|arch/zx/bifrost_l.h]] - BIFROSTL Multicolour engine
      * [[Header-Files|arch/zx/bifrost_h.h]] - BIFROSTH Multicolour engine
      * [[Header-Files|arch/zx/nirvana+.h]] - NIRVANA+ Multicolour engine
      * [[Header-Files|arch/zx/nirvana-.h]] - NIRVANA- Multicolour engine
      * [[Header-Files|arch/zx/sp1.h]] - SP1 software sprite engine for zx (games/sp1.h continues to work)
  * [[Header-Files|assert.h]] - assert() macro
  * [[Header-Files|compress.h]] - a collection of data compression tools
    * [[Header-Files|compress/aplib.h]] - aPLib decompression 
    * [[Header-Files|compress/zx7.h]] - optimal lz77 decompression
  * [[Header-Files|ctype.h]] - character classification
  * [[Header-Files|errno.h]] - errno definitions
  * [[Header-Files|fcntl.h]] - open posix level file desciptor
  * [[Header-Files|float.h]] - floating point characteristics
  * [[Header-Files|FONTS]]
    * [[Header-Files|font/fzx.h]] - fzx proportional fonts for bitmapped displays
  * [[Header-Files|GAMES]]
    * [[Header-Files|games/sp1.h]] - sp1 software sprite engine for bitmapped displays
  * [[Header-Files|input.h]] - direct interface with user-input devices (keyboard, joystick, mouse)
  * [[Header-Files|intrinsic.h]] - inline z80 instructions without impeding the optimizer
  * [[Header-Files|inttypes.h]] - format conversion of integer types
  * [[Header-Files|iso646.h]] - alternative spellings for operators
  * [[Header-Files|limits.h]] - sizes of integer types
  * [[Header-Files|malloc.h]] - standard C memory allocation
  * [[Header-Files|obstack.h]] - gnu obstack stack allocation
  * [[Header-Files|math.h]] - floating point math functions
  * [[Header-Files|rect.h]] - points, intervals and rectangles
  * [[Header-Files|setjmp.h]] - non-local jumps
  * [[Header-Files|sound.h]] - a collection of audio functions
    * [[Header-Files|sound/bit.h]] - audio generation functions using a 1-bit device
  * [[Header-Files|stdalign.h]] - alignment
  * [[Header-Files|stdarg.h]] - variable arguments
  * [[Header-Files|stdbool.h]] - boolean type
  * [[Header-Files|stddef.h]] - common definitions
  * [[Header-Files|stdint.h]] - standard names of integer types without ambiguity
  * [[Header-Files|stdio.h]] - stream input / output
  * [[Header-Files|stdlib.h]] - general utilities (sorting, number<->ascii, random numbers, ...)
  * [[Header-Files|stdnoreturn.h]] - Noreturn
  * [[Header-Files|string.h]] - string and raw memory manipulation
  * [[Header-Files|stropts.h]] - ioctl of devices
  * [[Header-Files|threads.h]] - threads
  * [[Header-Files|unistd.h]] - posix level input / output on file descriptors
  * [[Header-Files|z80.h]] - z80 related functions (precise delay, interrupts, port i/o ...)
