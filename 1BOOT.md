The First Stage Bootloader, or 1BOOT, allows the Second Stage Bootloader, or 2BOOT, to be updated.

1BOOT doesn't do very much. It knows:

- How to find the 2BOOT slots
- How to perform an integrity check on a 2BOOT slot
- How to find the version in a 2BOOT slot
- How to pick a correct 2BOOT slot to jump into

# Finding 2BOOT slots
The addresses of the 2BOOT slots and the size of the 2BOOT slots are defined when 1BOOT is compiled. The sizes are determined by the flash sector sizes that the 2BOOT slots will reside in.

1BOOT supports different sized 2BOOT slots to support microcontrollers which have different sector sizes at the start of flash.

# Integrity Check
The integrity check used to verify the integrity of a 2BOOT slot is a CRC32. Unlike 2BOOT, which supports an extensible integrity check mechanism, 1BOOT can only perform CRC32 checks. The image size and CRC32 result is stored in the [[metadata header|2BOOT Image Format#metadata-header]].

# 2BOOT Version Checks
The 2BOOT version is stored in the metadata header.

# Slot Selection Logic
1BOOT uses the following method to select a slot:

    IF VALID(SLOT1) OR VALID(SLOT2)
        IF VERSION(SLOT1) >= VERSION(SLOT2)
            BOOT(SLOT1)
        ELSE
            BOOT(SLOT2)
        ENDIF
    ELSEIF VALID(SLOT1)
        BOOT(SLOT1)
    ELSEIF VALID(SLOT2)
        BOOT(SLOT2)
    ELSE
        HCF()
    ENDIF
