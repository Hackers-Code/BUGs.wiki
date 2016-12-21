# Map file format
## Metadata
1. width ( 4 bytes - uint32 )
1. height ( 4 bytes - uint32 )

## Data
### Spawn point
* 0x01 + 4 bytes ( x ) + 4 bytes ( y )

### Block
* 0x02 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )

### Killing zone
* 0x03 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )