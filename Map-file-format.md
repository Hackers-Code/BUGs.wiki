# Map file format
## Metadata
0x00 + 0x6d + 0x61 + 0x70 + 0x01 ( version, must be 1 ) + 0x00 ( compression, must be 0 ) + 0x00 ( reserved ) + 0x00 ( reserved )

1. width ( 4 bytes - uint32 )
1. height ( 4 bytes - uint32 )

## Data
### Spawn point
0x01 + 4 bytes ( x ) + 4 bytes ( y )

### Block
0x02 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )

### Killing zone
0x03 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )