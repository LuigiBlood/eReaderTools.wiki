Cards are Z80 programs containing the data.  
`02008D70` - e-Card Course Data (can be edited freely)

## Course Card Format
### Overall
    Offset - Size     - Description
    -----------------------------------------
    0x0000 - 2 bytes  - Card Course Number
    0x0002 - 2 bytes  - Course Type ID
    0x0004 - 256bytes - Course Data

### Course Types
Changing the value changes the course's aesthetic and name.

- `00` : Mute City
- `01` : Big Blue
- `02` : Silence
- `03` : Port Town
- `04` : Red Canyon
- `05` : Fire Field
- `06` : Sand Ocean
- `07` : White Land
- `08` : Lightning
- `09` : Mist Flow
- `0A` : Illusion

### Course Data
Course Data is a grid of 16x16, each byte represents a block of track. 
When a track block is bigger than 1x1, it is inputted from the top left.

`805DCAAD` - Block Size Info (Horizontal then Vertical, and so on)

- `00` : `1x1` : Empty
- `01` : `1x1` : Start (to North)
- `02` : `2x5` : Vertical Road & Pit on Right Side
- `03` : `2x2` : ┌ Angled Turn (Down - Right)
- `05` : `1x1` : Horizontal Road
- `06` : `1x1` : Vertical Road
- `20` : `2x2` : ╭ Smooth Turn (Down - Right)
- `21` : `2x2` : ╮ Smooth Turn (Down - Left)
- `22` : `2x2` : ╯ Smooth Turn (Up - Left)
- `23` : `2x2` : ╰ Smooth Turn (Up - Right)
- `30` : `1x1` : Boost (North)
- `33` : `1x1` : Boost (East)
- `34` : `3x2` : \ Diagonal Road
- `35` : `3x2` : / Diagonal Road
- `36` : `2x3` : \ Diagonal Road
- `37` : `2x3` : / Diagonal Road
- `40` : `1x1` : Vertical Pit
- `41` : `1x1` : Horizontal Pit
- `56` : `1x6` : Jump Pad & Hole (To South)
- `57` : `1x6` : Jump Pad & Hole (To North)
- `5C` : `1x1` : ┌ Angled Turn (Down - Right)
- `5D` : `1x1` : ┐ Angled Turn (Down - Left)
- `5E` : `1x1` : └ Angled Turn (Up - Right)
- `5F` : `1x1` : ┘ Angled Turn (Up - Left)