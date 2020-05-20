Cards are Z80 programs containing the data.

## Course Card Format
### Overall
    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 2 bytes  - Card Course ID
    0x0002 - 2 bytes  - ????
    0x0024 - 224bytes - Course Data

### Course Data
   Course Data seems to be a grid of 16x14, each byte represents a block.