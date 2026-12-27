# Examples: watch

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/watch`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Watch 1: Spawn log

```lua
--@name Watch 1: Spawn log
-- Step 1 of 3 in examples/watch. Shows: an event of the world, here a thing being spawned,
-- and telling the kinds of things apart.
-- Try it: wire Log into a Text Screen and spawn props, a car, an NPC. Each gets a line with
-- its kind; Props, Vehicles and Others count them.
-- An event only tells of things the chip may see, by default its owner's. With Entities
-- switched off for chips it never fires.
-- Next: 2_blast_meter reads an explosion.
local Out = Chip.Outputs {
	Log = PortType.String, Props = PortType.Number, Vehicles = PortType.Number, Others = PortType.Number,
}

local LINES = 6
local lines = {}
local props, vehicles, others = 0, 0, 0

-- The handler runs in the chip's next tick, once for each thing.
Entities.Created:Connect(function(entity)
	-- IsA asks for one type; type() names the type a handle has.
	if entity:IsA(EntityType.Vehicle) then
		vehicles += 1
	elseif entity:IsA(EntityType.Prop) then
		props += 1
	else
		others += 1
	end

	table.insert(lines, `{type(entity)}: {entity.Name}`)
	if #lines > LINES then table.remove(lines, 1) end
	Out.Log.Value = table.concat(lines, "\n")
	Out.Props.Value, Out.Vehicles.Value, Out.Others.Value = props, vehicles, others
end)
```

## Watch 2: Blast meter

```lua
--@name Watch 2: Blast meter
-- Step 2 of 3 in examples/watch. Shows: an event that brings a value of its own, an Explosion,
-- with where it went off, how far it reaches, how strong it is and whose it was.
-- Try it: set off dynamite or a FluxWire Explosive. Blasts counts them, Distance is how far
-- from the chip the last one was, Radius and Damage what it had, and InReach is true when the
-- chip stood inside it. By names who is credited. Bang pulses each time: wire it into a lamp.
-- With Entities switched off for chips the event never fires.
-- Next: 3_obituary keeps a tally of what died.
local Out = Chip.Outputs {
	Blasts = PortType.Number, Distance = PortType.Number, Radius = PortType.Number,
	Damage = PortType.Number, InReach = PortType.Boolean, By = PortType.String, Bang = PortType.Trigger,
}

local me = Entities.Self()
local blasts = 0

Entities.Exploded:Connect(function(explosion)
	blasts += 1
	local distance = explosion.Position:Distance(me.Position)
	Out.Blasts.Value, Out.Distance.Value = blasts, math.round(distance)
	Out.Radius.Value, Out.Damage.Value = math.round(explosion.Radius), math.round(explosion.Damage)
	Out.InReach.Value = distance <= explosion.Radius

	-- Attacker is nil when nobody is credited, or when the chip may not see them.
	local by = explosion.Attacker
	-- Source is what blew up. It is mostly gone by the time the handler runs: IsValid tells.
	local source = explosion.Source
	local text = by and by.Name or "nobody"
	if source and source.IsValid then text = `{text} with {source.Name}` end
	Out.By.Value = text
	Out.Bang:Pulse()
end)
```

## Watch 3: Obituary

```lua
--@name Watch 3: Obituary
-- Step 3 of 3 in examples/watch. Shows: deaths of NPCs and other things with health, who did
-- it, and a tally kept in a table.
-- Try it: wire Tally into a Text Screen, spawn a few NPCs and fight them. Each death adds to
-- the count of its side: an NPC's faction, or the kind of thing for the rest. Last says who
-- died by whom, Deaths counts all. Pulse Reset to start anew.
-- Players have events of their own (Players.Died, Players.Killed): see examples/events.
-- With Entities switched off for chips the event never fires.
local Reset = Chip.Input("Reset", PortType.Trigger)
local Out = Chip.Outputs { Deaths = PortType.Number, Last = PortType.String, Tally = PortType.String }

local tally, deaths = {}, 0

local function show()
	-- pairs has no order: the sides are sorted by name so that the lines stay where they are.
	local sides = {}
	for side in pairs(tally) do table.insert(sides, side) end
	table.sort(sides)
	local rows = {}
	for _, side in ipairs(sides) do table.insert(rows, `{side}: {tally[side]}`) end
	Out.Tally.Value = table.concat(rows, "\n")
	Out.Deaths.Value = deaths
end

-- The attacker is left out when nobody did it: a fall, a fire.
Entities.Died:Connect(function(entity, attacker)
	-- Only an NPC has a Faction: ask for the type before reading what only that type has.
	local side = type(entity)
	if entity:IsA(EntityType.NPC) then side = entity.Faction or side end
	tally[side] = (tally[side] or 0) + 1
	deaths += 1
	Out.Last.Value = `{entity.Name} by {attacker and attacker.Name or "nobody"}`
	show()
end)

Reset.Changed:Connect(function()
	tally, deaths = {}, 0
	Out.Last.Value = ""
	show()
end)
```
