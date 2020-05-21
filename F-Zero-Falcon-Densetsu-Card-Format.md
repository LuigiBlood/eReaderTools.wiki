Cards are Z80 programs containing the data.

## Course Card Format
### Overall
    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 2 bytes  - Card Course Number
    0x0002 - 2 bytes  - Course Type ID
    0x0004 - 256bytes - Course Data

### Course Types
Changing the value changes the course's aesthetic and name.

- `04` : Red Canyon
- `05` : Fire Field
- `08` : Lightning

### Course Data
Course Data is a grid of 16x16, each byte represents a block of track.
- `00` : Empty
- `20` : ┌ Smooth Turn (2x2)
- `33` : Boost (East) (1x1?)