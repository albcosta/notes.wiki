Linux embedded
# The four elements of embedded Linux
Every project begins by obtaining, customizing, and deploying these four elements:
* **Toolchain**: This consists of the compiler and other tools needed to create code for your target device. Everything else depends on the toolchain.
* **Bootloader**: This is necessary to initialize the board and to load and boot the Linux kernel.
* **Kernel**: This is the heart of the system, managing system resources and interfacing with hardware.
* **Root filesystem**: This contains the libraries and programs that are run once the kernel has completed its initialization.

# Hardware for embedded Linux
## CPU
Looking at the source code for Linux 4.1, there are 30 architectures, each represented by a sub-directory in the arch/ directory. They are all 32- or 64-bit architectures, most with a memory management unit (MMU), but some without. The ones most often found in embedded devices are ARM, MIPS, PowerPC, and X86, each in 32- and 64-bit variants, and all of which have memory management units.

## RAM
16 MiB is a good minimum, although it is quite possible to run Linux using half that. It is even possible to run Linux with 4 MiB if you are prepared to go to the trouble of optimizing every part of the system. It may even be possible to get lower, but there comes a point at which it is no longer Linux.

## Storage
Thirdly, there is non-volatile storage, usually flash memory. 8 MiB is enough for a simple device such as a webcam or a simple router. As with RAM, you can create a workable Linux system with less storage if you really want to but, the lower you go, the harder it becomes. Linux has extensive support for flash storage devices, including raw NOR and NAND flash chips and managed flash in the form of SD cards, eMMC chips, USB flash memory, and so on.

## Debug port
A debug port is very useful, most commonly an RS-232 serial port. It does not have to be fitted on production boards, but makes board bring-up, debugging, and development much easier.

## Loading software
You need some means of loading software when starting from scratch. A few years ago, boards would have been fitted with a JTAG interface for this purpose, but modern SoCs have the ability to load boot code directly from removable media, especially SD and micro SD cards, or serial interfaces such as RS-232 or USB.

# Toolchain
A toolchain is the set of tools that compiles source code into executables that can run on your target device, and includes:
* a compiler
* a linker
* run-time libraries
Initially, you need one to build the other three elements of an embedded Linux system:
* the bootloader
* the kernel
* the root filesystem.
It has to be able to compile code written in assembly, C, and C++ since these are the languages used in the base open source packages.


