# This wiki may be incomplete

---

# Game functions
All game functions can be accessed from the `game` table (ex: `game.SendPacket`)

* [SendPacket](#SendPacket)
* [SendPacketRaw](#SendPacketRaw)
* [ProcessTankUpdatePacket](#ProcessTankUpdatePacket)
* [GetLocalPlayer](#GetLocalPlayer)
* [GetNetObjMgr](#GetNetObjMgr)
* [GetCamera](#GetCamera)
* [GetTileMap](#GetTileMap)
* [OnTextGameMessage](#OnTextGameMessage)
* [GetInventory](#GetInventory)
* [GetWorld](#GetWorld)
* [GetItemInfoMgr](#GetItemInfoMgr)
* [SetFPSLimit](#SetFPSLimit)

# Hooks
[How to use hooks](#h_Hooks)
* [SendPacket](#h_SendPacket)
* [SendPacketRaw](#h_SendPacketRaw)
* [ProcessTankUpdatePacket](#h_ProcessTankUpdatePacket)
* [OnVarlist](#h_OnVarlist)
* [OnTextGameMessage](#h_OnTextGameMessage)
* [DrawScaled](#h_DrawScaled)

# Objects
* [Packet](#Packet)
* [Vec2](#Vec2)
* [Player](#Player)
* [Camera](#Camera)
* [NetObjMgr](#NetObjMgr)
* [TileMap](#TileMap)
* [Tile](#Tile)
* [InventoryItem](#InventoryItem)
* [World](#World)
* [DroppedItem](#DroppedItem)
* [ItemInfo](#ItemInfo)

# Built-in functions
* [variant.Create](#variant_Create)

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
    {type=2,value="OnConsoleMessage"},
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

## GetNetObjMgr
`game.GetNetObjMgr()`

Returns the [NetObjMgr](#NetObjMgr) object of game's net object manager or nil if it doesn't exist.

Example:
```lua
-- Print the name of everyone in the world
local netobjmgr = game.GetNetObjMgr()
if netobjmgr then
    for _,pl in pairs(netobjmgr:GetPlayers()) do
        print(pl.name)
    end
end
```

## GetCamera
`game.GetCamera()`

Returns the [Camera](#Camera) object of game's camera or nil if it doesn't exist.

Example:
```lua
-- Print zoom level
local camera = game.GetCamera()
if camera then
    print(camera.zoom)
end
```

## GetTileMap
`game.GetTileMap()`

Returns the [TileMap](#TileMap) object of game's tilemap or nil if it doesn't exist.

Example:
```lua
-- Print width and height of a world
local tilemap = game.GetTileMap()
if tilemap then
    print(tilemap.width, tilemap.height)
end
```

## OnTextGameMessage
`game.ProcessTankUpdatePacket(message)`

Emulates a text packet being received from the server.

Example:
```lua
-- Play a super broadcast beep
game.OnTextGameMessage("action|play_sfx\nfile|audio/beep.wav\ndelayMS|0")
```

## GetInventory
`game.GetInventory()`

Returns a table containing each [InventoryItem](#InventoryItem) in player's inventory.

Example:
```lua
-- Print every item we have in our inventory
for _, item in pairs(game.GetInventory()) do
    print("Item: " .. item.id .. ", amount: " .. item.amount)
end
```

## GetWorld
`game.GetWorld()`

Returns the [World](#World) object of the world you are in or nil if it doesn't exist.

Example:
```lua
-- Prints all dropped items in a world
local world = game.GetWorld()
if world then
    for _, item in pairs(world:GetItems()) do
        print(item.amount .. " of item " .. item.id .. " dropped at " .. tostring(item.pos))
    end
end
```

## GetItemInfoMgr
`game.GetItemInfoMgr()`

Returns the [ItemInfoMgr](#ItemInfoMgr) object of game's item info manager.

Example:
```lua
-- Print the name of dirt
local info = game.GetItemInfoMgr():GetItemInfo(2)
if info then
    print(info.name)
end
```

## SetFPSLimit
`game.SetFPSLimit()`

Set game's fps limit.

Example:
```lua
game.SetFPSLimit(144)
```

---

<a id="h_Hooks"></a>
## Hooks
Hooks can be used with the following functions:  
`hook.Add(hook, name, function)`  
`hook.Remove(hook, name)`  
Where `hook` is the function that will be hooked, `name` is the identifier for the hook and `function` is the function that is going to be called for the hook.  
If `function` returns true, then the original function that was hooked will not be called.

<a id="h_SendPacket"></a>
### SendPacket hook
Hooks the [SendPacket](#SendPacket) function.

Example:
```lua
-- Prints all messages sent to the server
hook.Add("SendPacket", "hook for SendPacket", function(message, messageType)
    print(message)
end)
```

<a id="h_SendPacketRaw"></a>
### SendPacketRaw hook
Hooks the [SendPacketRaw](#SendPacketRaw) function.

Example:
```lua
-- Blocks self ban packets from being sent to the server
hook.Add("SendPacketRaw", "hook for SendPacketRaw", function(packet)
    if packet.type == 25 then
        print("Blocked self ban packet")
        return true
    end
end)
```

<a id="h_ProcessTankUpdatePacket"></a>
### ProcessTankUpdatePacket hook
Hooks the [ProcessTankUpdatePacket](#ProcessTankUpdatePacket) function.

Example:
```lua
hook.Add("ProcessTankUpdatePacket", "hook for ProcessTankUpdatePacket", function(packet)
    print("Received packet with type " .. packet.type .. " from the server")
end)
```

<a id="h_OnVarlist"></a>
### ProcessTankUpdatePacket hook
Intercepts all variantlists coming from the server.

Example:
```lua
-- Give ourselves unlimited zoom by setting mstate to 1
hook.Add("OnVarlist", "unlimited zoom", function(vlist, pkt)
    if vlist[1].value == "OnSpawn" and vlist[2].value:find("type|local") then
        vlist[2].value = vlist[2].value:gsub("\nmstate|0", "\nmstate|1")
        game.ProcessTankUpdatePacket(pkt, variant.Create(vlist))
        return true
    end
end)
```

<a id="h_OnTextGameMessage"></a>
### OnTextGameMessage hook
Hooks the [OnTextGameMessage](#OnTextGameMessage) function.

Example:
```lua
-- Print messages we receive from the server
hook.Add("OnTextGameMessage", "hook for OnTextGameMessage", function(message)
    print(message)
end)
```

<a id="h_DrawScaled"></a>
### DrawScaled hook
Hooks the DrawScaled function.

Example:
```lua
-- Replace all text drawn with "123"
hook.Add("DrawScaled", "hook for DrawScaled", function(x, y, text, scale, color, font)
    text = "123"
    game.DrawScaled(x, y, text, scale, color, font)
    return true
end)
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
A new [Vec2](#Vec2) object can be created with the `Vec2()` function.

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
| number | `netid` |
| number | `userid` |
| number | `skincolor` | Player skin color in BGRA format |
| bool | `mstate` |
| bool | `smstate` |

List of methods available for [Player](#Player) objects:  
* GetClothes()  
   Returns a table containing item IDs of clothes the player is wearing

## Camera
List of variables accessible from [Camera](#Camera) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number | `zoom` | Camera zoom level |

List of methods available for [Camera](#Camera) objects:  
* ScreenToWorld(screenPos)  
   Returns a [Vec2](#Vec2) of the corresponding world position of [Vec2](#Vec2) screenPos on the screen

* WorldToScreen(worldPos)  
   Returns a [Vec2](#Vec2) of the corresponding screen position of [Vec2](#Vec2) worldPos in the world

## NetObjMgr
List of methods available for [NetObjMgr](#NetObjMgr) objects:  
* GetPlayers()  
   Returns a table of [Player](#Player) objects for every player in the world with their netID as key.

## TileMap
List of variables accessible from [TileMap](#TileMap) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number | `width` | World width |
| number | `width` | World height |

List of methods available for [TileMap](#TileMap) objects:  
* TileAt(pos)  
   Takes a Vec2 argument and returns a [Tile](#Tile) object for the tile at given position.

## Tile
List of variables accessible from [Tile](#Tile) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number | `fg` | Foreground |
| number | `bg` | Background |

## InventoryItem
List of variables accessible from [InventoryItem](#InventoryItem) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number | `id` | Item ID |
| number | `amount` | Item amount |

## World
List of variables accessible from [World](#World) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| string | `name` | World name |

List of methods available for [World](#World) objects:  
* GetItems()  
   Returns a table of [DroppedItem](#DroppedItem) objects for every dropped item in the world.

## ItemInfoMgr

List of methods available for [ItemInfoMgr](#ItemInfoMgr) objects:  
* GetSize()  
   Returns the amount of items in the item info manager.

* GetItemInfo(id)
   Returns the [ItemInfo](#ItemInfo) object for an item with given id or nil if it doesn't exist. (You need to log in to the servers once to load items)

## ItemInfo
List of variables accessible from [ItemInfo](#ItemInfo) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number   | `id`   | Item ID |
| number   | `type`   | Item type |
| string | `name`   | Item name |

## DroppedItem
List of variables accessible from [DroppedItem](#DroppedItem) objects:
|   Type   |   Name   | Description |
| :------: | :------: | :---------: |
| number   | `x`   | Same as `pos` |
| number   | `y`   | Same as `pos` |
| [Vec2](#Vec2) | `pos`   | Same as `x` and `y` |
| number | `id` | Item ID |
| number | `amount` | Item amount |
| number | `index` | Item index |

---

<a id="variant_Create"></a>
## variant.Create
`variant.Create(vlist)`

Creates a variantlist from the table provided.

Example:
```lua
-- Send a console message to self
local pkt = Packet()
pkt.type = 1
pkt.flags = 8
pkt.netid = -1
local data = variant.Create({
    {type=2,value="OnConsoleMessage"},
    {type=2,value="hello"}
})
game.ProcessTankUpdatePacket(pkt, data)
```