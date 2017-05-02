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

# Working draft for version 2
## Metadata ( 16 bytes in total )
1. signature ( uint32BE, must be 0x006d6170 )
1. version ( uint8, must be 0x02 )
1. compression ( uint8, must be 0x00 )
1. reserved ( uint8, must be 0x00 )
1. reserved ( uint8, must be 0x00 )
1. width ( uint32BE )
1. height ( uint32BE )

## Data
### Spawn point
0x01 + ( uint32BE, x ) + ( uint32BE, y )

### Killing zone
0x03 + ( uint32BE, x ) + ( uint32BE, y ) + ( uint32BE, width ) + ( uint32BE, height )

### Holes
0x04 + ( uint32BE, x ) + ( uint32BE, y ) + ( uint32BE, radius )

## TODO
### Polygon
0x05 + ( uint8, points ) + points * [ ( uint32BE, x ) + ( uint32BE, y ) ]

**or**
### Block
0x02 + ( uint8, type ) 
if(type === 0 )
( uint8, points ) + points * [ ( uint32BE, x ) + ( uint32BE, y ) ]
if(type === 1 )
( uint32BE, x ) + ( uint32BE, y ) + ( uint32BE, width ) + ( uint32BE, height )
