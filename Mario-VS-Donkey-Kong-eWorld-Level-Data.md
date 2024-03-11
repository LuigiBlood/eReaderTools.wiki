# Extra

Unencrypted safe GameShark codes for enabling eWorld in MvDK (US and Japanese)

    //Enable eWorld
    D3000020 00000003
    03000062 00000001
    //Press L+R in Add Level menu to access the secret menu
    E002001A 03000020
    D3001341 00000003
    034E09C4 0000001C

# Header

Every word is little endian unless otherwise noted.

    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 4 bytes  - Checksum + 1
    0x0004 - 2 bytes  - Level Data Size (4 bytes?)
    0x0008 - 1 byte   - World Theme (0 to 5)
                           Sets background and tileset.
    0x0009 - 1 byte   - Level Setup
                           (Sets Intro and Time?)
    0x000A - 1 byte   - ???
    0x000B - 1 byte   - Music ID
    0x000C - 2 bytes  - Level Data Size
    0x000E - 2 bytes  - ???
    0x0010 - 32 bytes - Level Name (ASCII for USA, Shift-JIS for JPN)
    0x0030 - 4 bytes  - Settings (X0 00 00 00)
                           X = Skill (0 to 2)

    (Unique to Japanese Level Cards)
    0x0034 - 32 bytes - ???
    
    0x0034 (USA) or 0x0054 (JPN) - GBA LZ77 Compressed Level Data

## Checksum Calculation

Checksum is the sum of all little endian 16-bit words from all the data including header plus one.

# Level Data

The level data is decompressed directly to WRAM, meaning that a copy paste of a level made from WRAM should be enough.

    0x0000 - 2 bytes - Background X Shift (in pixels)
    0x0002 - 2 bytes - Background Y Shift (in pixels)
    0x0004 - 2 bytes - Level Width (in pixels)
    0x0006 - 2 bytes - Level Height (in pixels)
    0x0008 - 2 bytes - ???
    0x000A - 2 bytes - ???
    0x000C - Object Data

## Object Data

Object Data format is as follows:

    OOOO XX YY
    OOOO = Object ID
    XX = X Position
    YY = Y Position
