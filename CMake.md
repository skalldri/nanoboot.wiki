To support lots of different architectures, CMake needs to have a well defined structure so that all projects know what platform they need to compile for.

The CMake toolchains needs to define:

- A C / C++ compiler, assembler, linker, objdump, and objsize implementation
- A set of device-specific includes and C/C++ files that come from BSP provided by the vendor
- The path to the board-specific implementation of the nanoboot HAL for this board