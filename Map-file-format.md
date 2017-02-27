# Map file format
**NEW FILE FORMAT ISN'T SUPPORTED YET**
## Metadata ( 16 bytes in total )
1. signature ( 4 bytes - uint32, must be 0x006d6170 )
1. version ( 1 byte - uint8, must be 0x01 )
1. compression ( 1 byte - uint8, must be 0x00 )
1. reserved (1 byte - uint8, must be 0x00 )
1. reserved ( 1 byte - uint8, must be 0x00 )
1. width ( 4 bytes - uint32 )
1. height ( 4 bytes - uint32 )

## Data
### Spawn point
0x01 + 4 bytes ( x ) + 4 bytes ( y )

### Block
0x02 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )

### Killing zone
0x03 + 4 bytes ( x ) + 4 bytes ( y ) + 4 bytes ( width ) + 4 bytes ( height )