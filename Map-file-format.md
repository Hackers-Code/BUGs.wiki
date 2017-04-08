# Map file format
## Metadata ( 16 bytes in total )
1. signature ( 4 bytes - uint32BE, must be 0x006d6170 )
1. version ( 1 byte - uint8, must be 0x01 )
1. compression ( 1 byte - uint8, must be 0x00 )
1. reserved (1 byte - uint8, must be 0x00 )
1. reserved ( 1 byte - uint8, must be 0x00 )
1. width ( 4 bytes - uint32BE )
1. height ( 4 bytes - uint32BE )

## Data
### Spawn point
0x01 + 4 bytes ( uint32BE, x ) + 4 bytes ( uint32BE, y )

### Block
0x02 + 4 bytes ( uint32BE, x ) + 4 bytes ( uint32BE, y ) + 4 bytes ( uint32BE, width ) + 4 bytes ( uint32BE, height )

### Killing zone
0x03 + 4 bytes ( uint32BE, x ) + 4 bytes ( uint32BE, y ) + 4 bytes ( uint32BE, width ) + 4 bytes ( uint32BE, height )