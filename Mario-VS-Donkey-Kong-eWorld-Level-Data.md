# Header

    Offset - Size - Description
    -----------------------------------------
    0x0000 - 4 bytes - Checksum + 1
    0x0004 - 2 bytes - Level Data Size (LE)
    0x000C - 2 bytes - Level Data Size (LE)
    0x0010 - 32 bytes - Level Name (ASCII for USA, Shift-JIS for JPN)
    0x0020 - 4 bytes  - Unknown

    (Unique to Japanese Level Cards)
    0x0024 - 32 bytes - ???
    
    0x0024 or 0x0034 - Level Data

## Checksum Calculation

Checksum is the sum of all little endian 16-bit words from all the data including header plus one.

# Level Data

    Unknown