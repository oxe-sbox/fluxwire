# Players

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Who is on the server, as handles, and what happens to them.

### `Players.Died`

Event. Connect a handler: `Players.Died:Connect( function( player, attacker ) ... end )`

An event when a player died.

| The handler gets | What it is |
|---|---|
| `player` | Who died. |
| `attacker` | Who did it; nil when nobody did. |

*Runs on the server; needs `Library.Players`.*

```lua
local Deaths = Chip.Output("Deaths", PortType.Number)
Players.Died:Connect(function(player)
	Deaths.Value += 1
	print(player.Name, "died")
end)
```

### `Players.EnteredSeat`

Event. Connect a handler: `Players.EnteredSeat:Connect( function( player, seat ) ... end )`

An event when a player sat down in a seat or took the wheel of something.

| The handler gets | What it is |
|---|---|
| `player` | Who sat down. |
| `seat` | The seat, or what it is built into: a car's seat gives the car. |

*Runs on the server; needs `Library.Players`.*

### `Players.Hurt`

Event. Connect a handler: `Players.Hurt:Connect( function( player, damage ) ... end )`

An event when a player took damage.

| The handler gets | What it is |
|---|---|
| `player` | Who was hurt. |
| `damage` | The hit: how much got through, by whom, with what and where. |

*Runs on the server; needs `Library.Players`.*

```lua
local Hurt = Chip.Output("Hurt", PortType.String)
Players.Hurt:Connect(function(player, damage)
	Hurt.Value = `{player.Name} lost {math.round(damage.Damage)}`
end)
```

### `Players.Joined`

Event. Connect a handler: `Players.Joined:Connect( function( name, steamId ) ... end )`

An event when someone joined the server. Their handle comes with Spawned.

| The handler gets | What it is |
|---|---|
| `name` | Their name. |
| `steamId` | Their Steam id, as text. |

*Runs on the server; needs `Library.Players`.*

```lua
local Last = Chip.Output("Last", PortType.String)
Players.Joined:Connect(function(name)
	Last.Value = name
end)
```

### `Players.Killed`

Event. Connect a handler: `Players.Killed:Connect( function( player, victim ) ... end )`

An event when a player killed another player or an NPC.

| The handler gets | What it is |
|---|---|
| `player` | Who killed. |
| `victim` | Who died. |

*Runs on the server; needs `Library.Players`.*

### `Players.Left`

Event. Connect a handler: `Players.Left:Connect( function( name, steamId ) ... end )`

An event when someone left.

| The handler gets | What it is |
|---|---|
| `name` | Their name. |
| `steamId` | Their Steam id, as text. |

*Runs on the server; needs `Library.Players`.*

### `Players.LeftSeat`

Event. Connect a handler: `Players.LeftSeat:Connect( function( player, seat ) ... end )`

An event when a player got up from a seat or let go of what they drove.

| The handler gets | What it is |
|---|---|
| `player` | Who got up. |
| `seat` | The seat, or what it is built into. |

*Runs on the server; needs `Library.Players`.*

### `Players.Spawned`

Event. Connect a handler: `Players.Spawned:Connect( function( player ) ... end )`

An event when a player spawned or respawned.

| The handler gets | What it is |
|---|---|
| `player` | Who spawned. |

*Runs on the server; needs `Library.Players`.*

### `Players.All()`

Gives: `Player[]`

Every player, as a list of handles.

*Runs on the server; needs `Library.Players`; costs 30 steps and 1 for each thing found; can refuse with `Failure.NotAllowed`.*

```lua
local Count = Chip.Output("Count", PortType.Number)
Chip.Every(2, function()
	local players, why = Players.All()
	if players then Count.Value = #players else print("no players:", why) end
end)
```

### `Players.Find(name: string)`

Gives: `Player[]`

The players whose name holds the text, whatever the case, as a list of handles: one of exactly that name first. An empty list for nobody.

*Runs on the server; needs `Library.Players`; costs 30 steps and 1 for each thing found; can refuse with `Failure.NotAllowed`.*

```lua
local Name = Chip.Input("Name", PortType.String)
local Found = Chip.Output("Found", PortType.Number)
Name.Changed:Connect(function(name)
	local players = Players.Find(name)
	Found.Value = players and #players or 0
end)
```

### `Players.Owner()`

Gives: `Player`

The chip's owner as a handle; nil while they are not in the game.

*Runs on the server; needs `Library.Players`; can refuse with `Failure.NotAllowed`.*

```lua
local Owner = Chip.Output("Owner", PortType.String)
local owner = Players.Owner()
Owner.Value = owner and owner.Name or ""
```
