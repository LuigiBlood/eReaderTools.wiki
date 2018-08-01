# Header
Check header info here: http://problemkaputt.de/gbatek.htm#gbacartereaderdataformat

From Size Info:

    Strip Number:
        00 = Sound, 01 = Music, 02 = Pattern
    Strip Total Size does NOT count the preview image.

# Preview Image (Common to all types)
    Offset - Size      - Description
    ---------------------------------------------
    0x0030 - 32 bytes  - 16-bit Color Palette
    0x0050 - 384 bytes - 32x24 Image

# Music
    0x01D0 - Variable  - M4A (Sappy) Song Track Data
    ...    - Variable  - Garbage Data

# Sound
    0x01D0 - 12 bytes  - M4A Instrument Definition
                        (Pointer to Sample Data is set to 0)
    0x01DC - 16 bytes  - M4A Sample Header
    0x01EC - Variable  - Sample Data
    ...    - Variable  - Garbage Data

# Pattern
    Unknown