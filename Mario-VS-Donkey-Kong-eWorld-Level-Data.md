# Header

Every word is little endian unless otherwise noted.

    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 4 bytes  - Checksum + 1
    0x0004 - 2 bytes  - Level Data Size
    0x0008 - 1 byte?  - Color
    0x000C - 2 bytes  - Level Data Size
    0x0010 - 32 bytes - Level Name (ASCII for USA, Shift-JIS for JPN)
    0x0020 - 4 bytes  - Settings (X0 00 00 00)
                           X = Difficulty (0 to 2)

    (Unique to Japanese Level Cards)
    0x0024 - 32 bytes - ???
    
    0x0024 (USA) or 0x0034 (JPN) - Level Data

## Checksum Calculation

Checksum is the sum of all little endian 16-bit words from all the data including header plus one.

# Level Data

    0x0000 - 4 bytes - Unknown
    0x0004 - 2 bytes - Unknown
    0x0006 - 1 byte  - Removed
    0x0007 - 2 bytes - Unknown
    0x0009 - 2 bytes - Level Width
    0x000B - 2 bytes - Level Height?
    0x000D - 1 byte  - Removed
    0x000E - 2 bytes - Level Height?
    ...