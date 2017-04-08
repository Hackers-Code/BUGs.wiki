# Map file format
## Metadata ( 16 bytes in total )
1. signature ( uint32BE, must be 0x006d6170 )
1. version ( uint8, must be 0x01 )
1. compression ( uint8, must be 0x00 )
1. reserved ( uint8, must be 0x00 )
1. reserved ( uint8, must be 0x00 )
1. width ( uint32BE )
1. height ( uint32BE )

## Data
### Spawn point
0x01 + ( uint32BE, x ) + ( uint32BE, y )

### Block
0x02 + ( uint32BE, x ) + ( uint32BE, y ) + ( uint32BE, width ) + ( uint32BE, height )

### Killing zone
0x03 + ( uint32BE, x ) + ( uint32BE, y ) + ( uint32BE, width ) + ( uint32BE, height )