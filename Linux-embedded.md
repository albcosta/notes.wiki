Linux embedded
# The four elements of embedded Linux
Every project begins by obtaining, customizing, and deploying these four elements:
* **Toolchain**: This consists of the compiler and other tools needed to create code for your target device. Everything else depends on the toolchain.
* **Bootloader**: This is necessary to initialize the board and to load and boot the Linux kernel.
* **Kernel**: This is the heart of the system, managing system resources and interfacing with hardware.
* **Root filesystem**: This contains the libraries and programs that are run once the kernel has completed its initialization.