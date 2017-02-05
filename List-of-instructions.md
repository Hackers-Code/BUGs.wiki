# List of instructions
## Table of contents
1. [Client instructions](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#client-instructions)
1. [Server instructions](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#server-instructions)
1. [Room instructions](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#room-instructions)
1. [Game instructions](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#game-instructions)
1. [Warfare instructions](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#warfare)
1. [Errors](https://github.com/Hackers-Code/Creepy-crawlies/wiki/List-of-instructions#errors)

## Client instructions
### 0x00
* description: kick from server
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, length ) + $length bytes ( string, reason )

### 0x01
* description: reserve nickname
* sender: client
* socket: TCP
* parameters: 20 bytes ( string, nickname )

### 0x02
* description: nickname status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x03
* description: leave lobby / game
* sender: client
* socket: TCP
* parameters: none

### 0x04
* description: kick from lobby / game
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, length ), $length bytes ( string, reason )

### 0x05
* description: send id
* sender: server
* socket: TCP
* parameters: 4 bytes ( uint32, id )

### 0x06
* description: start UDP
* sender: client
* socket: UDP
* parameters: 4 bytes ( uint32, id )

### 0x07
* description: confirm UDP
* sender: server
* socket: UDP
* parameters: none

### 0x08
* description: keep alive UDP socket
* sender: server
* socket: UDP
* parameters: none

## Server instructions
### 0x10
* description: list games looking for players
* sender: client
* socket: TCP
* parameters: none

### 0x11
* description: list games looking for players
* sender: server
* socket: TCP
* parameters: 4 bytes ( uint32, count ) + $count * { 4 bytes ( uint32, id ) + 20 bytes ( string, name ) }

## Room instructions
### 0x20
* description: create room
* sender: client
* socket: TCP
* parameters: 20 bytes ( string, name ) + 1 byte ( uint8, length ) + $length bytes ( string, password )

### 0x21
* description: create room status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x22
* description: set game physics ( optional )
* sender: client
* socket: TCP
* parameters: 2 bytes ( uint16, gravity ) + 2 bytes ( uint16, jump height ) + 2 bytes ( uint16, max speed Y ) + 2 bytes ( uint16, max speed X)

### 0x23
* description: set game physics status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x24
* description: set game configuration 
* sender: client
* socket: TCP
* parameters: 4 bytes ( uint32, map ) + 1 byte ( uint8, players )

### 0x25
* description: set game configuration status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x26
* description: join game
* sender: client
* socket: TCP
* parameters: 4 bytes ( uint32, id ) + 1 byte ( uint8, length ) + $length bytes ( string, password ) 

### 0x27
* description: join game status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status ) + 1 byte ( uint8, player id )

### 0x28
* description: get lobby information
* sender: client
* socket: TCP
* parameters: none

### 0x29
* description: lobby information
* sender: server
* socket: TCP
* parameters: 4 bytes ( uint32, map ) + 2 bytes ( uint16, gravity ) + 2 bytes ( int16, jump height ) + 2 bytes ( uint16, max speed Y) + 2 bytes ( uint16, max speed X ) + 1 byte ( uint8, required players number )

### 0x2A
* description: set character properties
* sender: client
* socket: TCP
* parameters: 1 byte ( uint8, colour R ) + 1 byte ( uint8, colour G ) + 1 byte ( uint8, colour B ) + 1 byte ( uint8, mask )

### 0x2B
* description: set character properties status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x2C
* description: switch ready
* sender: client
* socket: TCP
* parameters: none

### 0x2D
* description: switch ready status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )

### 0x2E
* description: list players in lobby
* sender: client
* socket: TCP
* parameters: none

### 0x2F
* description: list players in lobby
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, ready players ) + 4 bytes ( uint32, count ) + $count * { 1 byte( id ) + 20 bytes( name ) + 3 bytes ( 3 x uint8, colour ) + 1 byte ( uint8, mask ) }

## Game instructions
### 0x30
* description: game started
* sender: server
* socket: TCP
* parameters: none

### 0x31
* description: map loaded
* sender: client
* socket: TCP
* parameters: none

### 0x32
* description: send game data
* sender: server
* socket: UDP
* parameters: 4 bytes ( uint32, tick ) + 4 bytes ( uint32, count ) + $count * { 1 byte ( uint8, owner id ) + 1 byte ( uint8, angle divided by 2 ) + 4 bytes ( uint32, x ) + 4 bytes( uint32, y ) + 1 byte ( uint8, HP ) + 1 byte ( uint8, worm id ) + 2 bytes ( int16, speed X) + 2 bytes ( int16, speed Y) }

### 0x33
* description: next turn
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, worm ) + 1 byte ( uint8, player )

### 0x35
* description: send time left
* sender: server
* socket: UDP
* parameters: 4 bytes ( uint32, tick ) + 1 byte ( uint8, seconds )

### 0x36
* description: end move
* sender: server
* socket: TCP
* parameters: none

### 0x37
* description: jump
* sender: client
* socket: UDP
* parameters: none

### 0x38
* description: move left switch
* sender: client
* socket: UDP
* parameters: none

### 0x39
* description: move right switch
* sender: client
* socket: UDP
* parameters: none

### 0x3A
* description: end of game, send players ( 1st place - last place )
* sender: server
* socket: TCP
* parameters: 4 bytes ( uint32, count ) + $count * { 1 byte ( uint8, player ) }

### 0x3B
* description: set angle
* sender: client
* socket: UDP
* parameters: 1 byte ( int8, angle, if angle > 0 server will add 2 to angle, if angle < 0 server will subtract 2 from angle )

## Warfare
### 0x40
* description: get weapons
* sender: client
* socket: UDP
* parameters: none

### 0x41
* description: send weapons
* sender: server
* socket: UDP
* parameters: 4 byte ( uint32, count ) + $count * { 1 byte ( uint8, id ) + 1 byte ( int8, usages ) }

### 0x42
* description: select weapon
* sender: client
* socket: UDP
* parameters: 1 byte ( uint8, weapon_id )

### 0x43
* description: use selected weapon
* sender: client
* socket: UDP
* parameters: 1 byte ( parameter - power / worm_id )

### 0x44
* description: send select weapon
* sender: server
* socket: UDP
* parameters: 1 byte ( uint8, weapon_id )

### 0x45
* description: send used weapon
* sender: server
* socket: UDP
* parameters: 1 byte ( parameter - power / worm_id )

## Errors
### 0xe0
* description: unknown opcode
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, length ) + $length bytes ( string, message )

### 0xe1
* description: bad parameters
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, length ) + $length bytes ( string, message )

### 0xe2
* description: server error
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, length ) + $length bytes ( string, message )