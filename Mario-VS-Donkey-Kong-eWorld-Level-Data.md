# Header

Every word is little endian unless otherwise noted.

    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 4 bytes  - Checksum + 1
    0x0004 - 2 bytes  - Level Data Size
    0x0008 - 1 byte   - Color (0 to 5)
                          0 = Dark Blue
                          1 = Lime Green
                          2 = Orange
                          3 = Magenta
                          4 = Blue
                          5 = Purple
    0x0009 - 1 byte   - Level Type (Sets Intro and Time?)
    0x000B - 1 byte   - Music ID
    0x000C - 2 bytes  - Level Data Size
    0x0010 - 32 bytes - Level Name (ASCII for USA, Shift-JIS for JPN)
    0x0020 - 4 bytes  - Settings (X0 00 00 00)
                           X = Skill (0 to 2)

    (Unique to Japanese Level Cards)
    0x0024 - 32 bytes - ???
    
    0x0024 (USA) or 0x0034 (JPN) - Level Data

## Checksum Calculation

Checksum is the sum of all little endian 16-bit words from all the data including header plus one.

# Level Data

    0x0000 - 4 bytes - Unknown
    0x0004 - 2 bytes - Unknown
    0x0009 - 2 bytes - Level Width
    0x000B - 2 bytes - Level Height?
    0x000E - 2 bytes - Level Height?
    ...