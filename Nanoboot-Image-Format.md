nanoboot Images (.ni files) are binary image files which can be written to devices to update the 2BOOT or app image in flash.

# Image Layout
nanoboot images must be valid applications on the target platform. To enable maximum compatibility, nanoboot images contain a number of sectors:

    [    METADATA HEADER   ]
    [      DATA CHUNK 0    ]
    [INTERRUPT VECTOR TABLE]
    [      DATA CHUNK 1    ]
    [     APPLICATION      ]

DATA CHUNK 0 and DATA CHUNK 1 are optional chunks, and can be omitted if unused. But why do these chunks exist at all?

# DATA CHUNK 0 (DC0)
Many ARM processors require that the Interrupt Vector Table be located in a memory location with particular alignment. By adding an optional data chunk between the metadata header and the IVT, we allow nanoboot images to specify their own padding / alignment, and most importantly, we allow them to store potentially useful data in those sectors. DATA CHUNK 0 is optional.

# DATA CHUNK 1 (DC1)
Another compatibility option. DATA CHUNK 1 builds padding into the design of the image format. Adding an extra DATA CHUNK after the IVT ensures that if, for some reason, DATA CHUNK 0 cannot be used on a particular platform, DATA CHUNK 1 is available as extra storage space. Like DATA CHUNK 0, DATA CHUNK 1 is optional.

# Metadata Header
The metadata header must always be the first entry in an image. It contains data about the image that is needed to locate the other sectors, as well as the CRC32 for the image.

At the time of writing, this is the layout of the metadata header. Each block is a UINT32

    [        CRC32         ]
    [      IMAGE SIZE      ]
    [ PLATFORM ID + SECTOR ]
    [     MAGIC NUMBER     ]
    [    MAJOR VERSION     ]
    [    MINOR VERSION     ]
    [      REVISION        ]
    [  DC0 START ADDRESS   ]
    [      DC0 SIZE        ]
    [  IVT START ADDRESS   ]
    [      IVT SIZE        ]
    [  DC1 START ADDRESS   ]
    [      DC1 SIZE        ]
    [  APP START ADDRESS   ]
    [      APP SIZE        ]
    [   APP ENTRY POINT    ]
    [    RESERVED x16      ]

The metadata header is a 128 byte block reserved for nanoboot use. Data specific to a single implementation of nanoboot should not be placed in the metadata header: instead, it should be placed in DC0, DC1, or a custom data structure in the application.

# CRC32
The CRC32 is the first 4 bytes of the image. It is followed by 4 bytes which describe the image size.
The CRC32 is run over all bytes of the image, excluding the first 4 bytes. During compilation, the first 4 bytes of the image must be reserved. They can be filled with any value. After the binary file has been produced, nanoboot images are CRC'd starting with the 5th byte. If the binary output file were represented as an array BYTE[], the CRC would start at BYTE[4] and continue until BYTE[BYTE.Length() - 1]. That CRC32 value is then written into the first 4 bytes of the image to produce a valid .ni file.

The image size is already correct, because the CRC32 is not appended to the image but is already part of the image as a reserved section during compile time.

# Image Size
Image sizes must be a multiple of 4 bytes. If an image compiles to a non-multiple of 4 bytes, 0x00's must be appended to the image to round up to a multiple of 4 bytes. Image size includes the metadata header (this means the minimum value for Image Size is 128).

# Platform ID + Sector
The Platform ID is a 28-bit integer which uniquely identifies the MCU that a nanoboot image is intended for. All nanoboot components have a compile-time definition identifying the correct platform ID. 1BOOT and 2BOOT will reject application and 2BOOT images with incorrect platform IDs. If somehow an image for an incorrect platform is loaded into the scratch sector, the platform ID is intended to detect that an otherwise valid image is invalid on this platform.

Platform IDs map to the following MCUs:

| MCU | Platform ID |
| --- | --- |
| Reserved, invalid | 0x0 |
| nrf52832 | 0x1 |
| atxmega32e5 | 0x2 |
| Reserved, invalid | 0xFFFFFFF |


The sector is a 4-bit identifier which indicates which part of nanoboot the image is intended for. The sector IDs map to the following nanoboot components:

| Nanoboot Component | Sector ID |
| --- | --- |
| Reserved, invalid | 0x0 |
| 1BOOT | 0x1 |
| 2BOOT | 0x2 |
| Application | 0x3 |
| Reserved, invalid | 0xF |

# Magic Number
This magic number is a fixed, constant value across all nanoboot images. It's used to quickly check if a sector of flash might contain a valid nanoboot image: if this magic number is present, a full CRC / metadata validation will be run. If this value is not present, a nanoboot image is considered invalid.

The magic word is 0x4E414E4F, which is "NANO" in ASCII.

# App Entry Point
The App Entry Point must be a multiple of 4 bytes.