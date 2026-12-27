# Entities

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

The chip's place in the world, and what is around it. What a chip sees is the server's choice: by default its owner's objects and the players.

### `Entities.Created`

Event. Connect a handler: `Entities.Created:Connect( function( entity ) ... end )`

An event when a player spawned something the chip may see.

| The handler gets | What it is |
|---|---|
| `entity` | What was spawned. |

*Runs on the server; needs `Library.Entities`.*

### `Entities.Died`

Event. Connect a handler: `Entities.Died:Connect( function( entity, attacker ) ... end )`

An event when an NPC or another thing with health died.

| The handler gets | What it is |
|---|---|
| `entity` | What died. |
| `attacker` | Who did it; nil when nobody did. |

*Runs on the server; needs `Library.Entities`.*

### `Entities.Exploded`

Event. Connect a handler: `Entities.Exploded:Connect( function( explosion ) ... end )`

An event when something blew up: dynamite, a grenade, a rocket.

| The handler gets | What it is |
|---|---|
| `explosion` | The explosion: where, how far, how strong and whose. |

*Runs on the server; needs `Library.Entities`.*

### `Entities.Hurt`

Event. Connect a handler: `Entities.Hurt:Connect( function( entity, damage ) ... end )`

An event when an NPC or another thing with health took damage. A player's damage is Players.Hurt.

| The handler gets | What it is |
|---|---|
| `entity` | What was hurt. |
| `damage` | The hit: how much got through, by whom, with what and where. |

*Runs on the server; needs `Library.Entities`.*

### `Entities.Find(type: EntityType)`

Gives: `Entity[]`

What the chip may see of one type, EntityType.NPC, Prop, Vehicle, Hologram or Part, as a list of handles, at most 64. Players are Players.All().

*Runs on the server; needs `Library.Entities`; costs 30 steps and 1 for each thing found; can refuse with `Failure.NotAllowed`.*

```lua
local Parts = Chip.Output("Parts", PortType.Number)
local found, why = Entities.Find(EntityType.Part)
if found then Parts.Value = #found else print("no search:", why) end
```

### `Entities.FindInSphere(center: Vector3, radius: number)`

Gives: `Entity[]`

The objects within radius of center that the chip may see, the nearest first, at most 64; players and the chip itself are left out.

*Runs on the server; needs `Library.Entities`; costs 30 steps and 1 for each thing found; can refuse with `Failure.NotAllowed`.*

```lua
local Near = Chip.Output("Near", PortType.Number)
local me = Entities.Self()
Chip.Every(1, function()
	local found = Entities.FindInSphere(me.Position, 300)
	Near.Value = found and #found or 0
end)
```

### `Entities.Self()`

Gives: `Part`

The chip itself as a handle.

*Runs on the server.*

```lua
local Height = Chip.Output("Height", PortType.Number)
local me = Entities.Self()
Chip.Every(0.5, function()
	Height.Value = me.Position.z
end)
```

### `Entities.Trace(from: Vector3, to: Vector3)`

Gives: `table`

A ray from one point to another: a table with Hit, Position (where it stopped), Normal, and Entity, the handle of what it hit if the chip may see it. The chip and the prop it sits on are left out.

*Runs on the server; needs `Library.Entities`; costs 30 steps; can refuse with `Failure.NotAllowed`.*
