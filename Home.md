Welcome to the nanoboot wiki!

# What is nanoboot

nanoboot is a tiny bootloader for ARM Cortex-M microprocessors. I was inspired to write nanoboot after having continuously re-written bootloaders time and time again for a number of different projects. I wanted to have something standard that I could apply to projects to get running quickly, and get a number of features out of the box that normally take a while to implement on a project.

# nanoboot structure

nanoboot is composed of two parts: the first stage bootloader (1BOOT) which does very simple bootstrapping, picks the correct 2BOOT bootloader to boot, and then jumps into the 2BOOT bootloader.

2BOOT is where all the advanced functions live: disaster application recovery, bootloader updates, and other device management functions live here.

# Getting Started

nanoboot is in the design phase at the moment. If you're interested in contributing, add feature requests to this project's issues (ideally with a proposed implementation!) and we can start working on getting them worked into this design document.

To learn more about how nanoboot works, start with the wiki page on 1BOOT.
