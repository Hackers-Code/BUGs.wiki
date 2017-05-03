# List of instructions

<table>
<tr>
<th>Opcode</th>
<th>Name</th>
<th>Sender</th>
<th>Socket</th>
<th>Parameters</th>
</tr>
<tr>
<th colspan="5">Client instructions</th>
</tr>
<tr>
<td>0x00</td>
<td>Kick from server</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint8 - length</li>
<li>{length bytes} - reason</li>
</ol>
</td>
</tr>
<tr>
<td>0x01</td>
<td>Reserve nickname</td>
<td>Client</td>
<td>TCP</td>
<td>
<ol>
<li>20 bytes - nickname</li>
</ol>
</td>
</tr>
<tr>
<td>0x02</td>
<td>Reserve nickname status</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>boolean - status</li>
</ol>
</td>
</tr>
<tr>
<td>0x03</td>
<td>Leave lobby/game</td>
<td>Client</td>
<td>TCP</td>
<td>
<i>none</i>
</td>
</tr>
<tr>
<td>0x04</td>
<td>Kick from lobby / game</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint8 - length</li>
<li>{length} bytes - reason</li>
</ol>
</td>
</tr>
<tr>
<td>0x05</td>
<td>Send unique ID</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint32 - id</li>
</ol>
</td>
</tr>
<tr>
<td>0x06</td>
<td>Start UDP</td>
<td>Client</td>
<td>UDP</td>
<td>
<ol>
<li>uint32 - id</li>
</ol>
</td>
</tr>
<tr>
<td>0x07</td>
<td>Start UDP</td>
<td>Server</td>
<td>UDP</td>
<td>
<i>none</i>
</td>
</tr>
<tr>
<td>0x08</td>
<td>Keep alive UDP socket</td>
<td>Server</td>
<td>UDP</td>
<td>
<i>none</i>
</td>
</tr>
<tr>
<th colspan="5">Server instructions</th>
</tr>
<tr>
<td>0x10</td>
<td>List games looking for players</td>
<td>Client</td>
<td>TCP</td>
<td>
<i>none</i>
</td>
</tr>
<tr>
<td>0x11</td>
<td>List games looking for players</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint32 - count</li>
<li>
{count} times:
<ol>
<li>uint32 - id</li>
<li>20 bytes- name</li>
</ol>
</li>
</ol>
</td>
</tr>
<tr>
<th colspan="5">Room instructions</th>
</tr>
<tr>
<td>0x20</td>
<td>Create room</td>
<td>Client</td>
<td>TCP</td>
<td>
<ol>
<li>20 bytes - name</li>
<li>uint8 - length</li>
<li>{length} bytes - password</li>
</ol>
</td>
</tr>
<tr>
<td>0x21</td>
<td>Create room status</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>boolean - status</li>
</ol>
</td>
</tr>
<tr>
<td>0x22</td>
<td>Set game physics</td>
<td>Client</td>
<td>TCP</td>
<td>
<ol>
<li>2 bytes ( uint16, gravity )</li>
<li>2 bytes ( int16, jump height )</li>
<li>2 bytes ( uint16, max speed Y )</li>
<li>2 bytes ( uint16, max speed X)</li>
</ol>
</td>
</tr>
<tr>
<td>0x23</td>
<td>Set game physics status</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>boolean - status</li>
</ol>
</td>
</tr>
<tr>
<td>0x24</td>
<td>Set game configuration</td>
<td>Client</td>
<td>TCP</td>
<td>
<ol>
<li>uint32 - map</li>
<li>uint8 - players</li>
</ol>
</td>
</tr>
<tr>
### 0x25
* description: set game configuration status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )
</tr>
<tr>
### 0x26
* description: join game
* sender: client
* socket: TCP
* parameters: 4 bytes ( uint32, id ) + 1 byte ( uint8, length ) + $length bytes ( string, password ) 
</tr>
<tr>
### 0x27
* description: join game status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status ) + 1 byte ( uint8, player id )
</tr>
<tr>
### 0x28
* description: get lobby information
* sender: client
* socket: TCP
* parameters: none
</tr>
<tr>
### 0x29
* description: lobby information
* sender: server
* socket: TCP
* parameters: 4 bytes ( uint32, map ) + 2 bytes ( uint16, gravity ) + 2 bytes ( int16, jump height ) + 2 bytes ( uint16, max speed Y) + 2 bytes ( uint16, max speed X ) + 1 byte ( uint8, required players number )
</tr>
<tr>
### 0x2A
* description: set character properties
* sender: client
* socket: TCP
* parameters: 1 byte ( uint8, colour R ) + 1 byte ( uint8, colour G ) + 1 byte ( uint8, colour B ) + 1 byte ( uint8, mask )
</tr>
<tr>
### 0x2B
* description: set character properties status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )
</tr>
<tr>
### 0x2C
* description: switch ready
* sender: client
* socket: TCP
* parameters: none
</tr>
<tr>
### 0x2D
* description: switch ready status
* sender: server
* socket: TCP
* parameters: 1 byte ( boolean, status )
</tr>
<tr>
### 0x2E
* description: list players in lobby
* sender: client
* socket: TCP
* parameters: none
</tr>
<tr>
### 0x2F
* description: list players in lobby
* sender: server
* socket: TCP
* parameters: 1 byte ( uint8, ready players ) + 4 bytes ( uint32, count ) + $count * { 1 byte( id ) + 20 bytes( name ) + 3 bytes ( 3 x uint8, colour ) + 1 byte ( uint8, mask ) }
</tr>
<tr>
<th colspan="5">Game instructions</th>
</tr>
<tr>
<th colspan="5">Warfare instructions</th>
</tr>
<tr>
<th colspan="5">Errors</th>
</tr>
<tr>
<td>0xe0</td>
<td>Unknown opcode</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint8 - length</li>
<li>{length} bytes - message</li>
</ol>
</td>
</tr>
<tr>
<td>0xe1</td>
<td>Bad parameters</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint8 - length</li>
<li>{length} bytes - message</li>
</ol>
</td>
</tr>
<tr>
<td>0xe2</td>
<td>Server error</td>
<td>Server</td>
<td>TCP</td>
<td>
<ol>
<li>uint8 - length</li>
<li>{length} bytes - message</li>
</ol>
</td>
</tr>
</table>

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
* parameters: 1 byte ( uint8, angle divided by 2 )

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