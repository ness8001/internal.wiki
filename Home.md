# This wiki is incomplete

---

# Game functions
All game functions can be accessed from the `game` table (ex: `game.SendPacket`)

* [SendPacket](#SendPacket)
* [SendPacketRaw](#SendPacketRaw)
* [ProcessTankUpdatePacket](#ProcessTankUpdatePacket)
* [GetLocalPlayer](#GetLocalPlayer)

# Objects
* [Packet](#Packet)
* [Vec2](#Vec2)
* [Player](#Player)

---

## SendPacket
`game.SendPacket(message, type)`

Sends a game message to the server.

Example:
```lua
game.SendPacket("action|input\n|text|hello", 2)
```

## SendPacketRaw
`game.SendPacketRaw(packet)`

Sends a game update packet to the server. Takes [Packet](#Packet) as parameter.

Example:
```lua
-- Send an empty packet to the server
local packet = Packet()
game.SendPacketRaw(packet)
```

## ProcessTankUpdatePacket
`game.ProcessTankUpdatePacket(packet [, exData])`

Emulates a packet being received from the server.

Example:
```lua
-- Send a console message to self
local pkt = Packet()
pkt.type = 1
pkt.flags = 8
pkt.netid = -1
local data = variant.Create({
    {type=2,value="OnTextOverlay"},
    {type=2,value="hello"}
})
game.ProcessTankUpdatePacket(pkt, data)
```

## GetLocalPlayer
`game.GetLocalPlayer()`

Returns the [Player](#Player) object of the local player (you) or nil if it doesn't exist.

Example:
```lua
-- Print local player's name
local pl = game.GetLocalPlayer()
if pl then
    print(pl.name)
end
```

---

## Packet
List of variables accessible from [Packet](#Packet) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number   | `type`   | Packet type |
| number   | `byte1`   |
| number   | `byte2`   |
| number   | `byte3`   |
| number   | `netid`   |
| number   | `extra1`   |
| number   | `flags`   |
| number   | `extra2`   |
| number   | `id`   |
| number   | `x`   | Same as `pos` |
| number   | `y`   | Same as `pos` |
| [Vec2](#Vec2) | `pos`   | Same as `x` and `y` |
| number   | `xspeed`   | Same as `vel` |
| number   | `yspeed`   | Same as `vel` |
| [Vec2](#Vec2) | `vel`   | Same as `xspeed` and `yspeed` |
| number   | `particle_time`   |
| number   | `xpunch`   |
| number   | `ypunch`   |
| number   | `datasize` | Extended data size |

List of methods available for [Packet](#Packet) objects:

* GetData()

   Returns a string that contains extended data of the packet

## Vec2
List of variables accessible from [Vec2](#Vec2) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number   | `x`   |
| number   | `y`   |

List of methods available for [Vec2](#Vec2) objects:

* length()

   Returns the length of the vector

## Player
List of variables accessible from [Player](#Player) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| [Vec2](#Vec2)   | `pos`   | Player position |
| [Vec2](#Vec2)   | `size`   | Player rectangle size |
| string | `name` |
| number | netid |
| number | userid |
| number | skincolor | Player skin color in BGRA format |