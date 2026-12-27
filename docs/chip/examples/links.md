# Examples: links

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/links`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Links 1: One part

```lua
--@name Links 1: One part
-- Step 1 of 3 in examples/links. Shows: a Link input, which holds a FluxWire part itself, and
-- the part read and driven by the names of its ports.
-- Try it: place a Lamp and wire its Link output into Lamp. The chip blinks it, without a wire
-- into the lamp's On. Wire a Button's Link into Button and it blinks only while the button is on.
-- Every FluxWire part has a Link output, and a Link input takes nothing else.
-- Next: 2_who_is_it takes any thing of the world through an Entity input.
local Lamp = Chip.Input("Lamp", PortType.Link)
local Button = Chip.Input("Button", PortType.Link)
local Status = Chip.Output("Status", PortType.String)

local EVERY = 0.5
local lit = false

Chip.Every(EVERY, function()
	-- Value is the part, or nil while nothing is wired.
	local lamp = Lamp.Value
	if not lamp then
		Status.Value = "wire a Lamp's Link into Lamp"
		return
	end

	-- Output reads a port by its name; a part without one gives nil and the reason.
	local button = Button.Value
	local mayBlink = not button or button:Output("On") == true
	lit = mayBlink and not lit

	-- SetInput drives an input without a wire. It is refused for a part that has no such input
	-- and for an input a wire feeds: the wire wins.
	local ok, why = lamp:SetInput("On", lit)
	if ok then
		Status.Value = lamp.Name .. (if lit then " is on" else " is off")
	else
		-- The reason is a member of the enum Failure; its Name is its text.
		Status.Value = `{lamp.Name} refused: {why.Name}`
	end
end)
```

## Links 2: Who is it

```lua
--@name Links 2: Who is it
-- Step 2 of 3 in examples/links. Shows: an Entity input, which holds a player, an NPC or an
-- object as a handle, and what a handle tells whatever its type is.
-- Try it: wire a Pod Controller's Driver or any part's Link into Thing. Name and Kind say what
-- it is, Distance how far from the chip it is, Health what it has left (-1 for a thing without
-- health). Text is all of it on one line, for a Text Screen.
-- Next: 3_a_list sends many values over one wire with an Array port.
local Thing = Chip.Input("Thing", PortType.Entity)
local Out = Chip.Outputs {
	Name = PortType.String, Kind = PortType.String, Distance = PortType.Number,
	Health = PortType.Number, Text = PortType.String,
}

local EVERY = 0.5
local me = Entities.Self()

local function describe(thing)
	-- nil while nothing is wired; IsValid is false for a thing that is gone or hidden from the chip.
	if not thing or not thing.IsValid then
		Out.Name.Value, Out.Kind.Value, Out.Distance.Value, Out.Health.Value = "", "", 0, -1
		Out.Text.Value = "nothing"
		return
	end

	-- type() names the type of a handle, such as Player, NPC, Prop, Vehicle or Part, and Entity
	-- for a thing that is none of the types a chip knows.
	local kind = type(thing)
	local distance = math.round(thing.Position:Distance(me.Position))
	-- Only what can be hurt has Health, and a prop that cannot break reads nil.
	local health = thing:IsA(Capability.Damageable) and thing.Health or -1

	Out.Name.Value, Out.Kind.Value, Out.Distance.Value, Out.Health.Value = thing.Name, kind, distance, health
	Out.Text.Value = `{thing.Name} ({kind}), {distance} away`
end

-- A new thing on the wire, or none any more.
Thing.Changed:Connect(describe)
-- What it tells changes while the wire stays the same: read it again now and then.
Chip.Every(EVERY, function() describe(Thing.Value) end)
```

## Links 3: A list on a wire

```lua
--@name Links 3: A list on a wire
-- Step 3 of 3 in examples/links. Shows: Array ports, which carry a whole list over one wire.
-- Try it: wire an array gate's output into Numbers; with nothing wired the chip takes a sample.
-- Sorted is the list in rising order, Sum, Highest and Count tell about it. Pulse Add and the
-- number on Number joins a list the chip keeps itself, sent on Collected: wire that into
-- another chip's Numbers.
local In = Chip.Inputs { Numbers = PortType.Array, Add = PortType.Trigger, Number = PortType.Number }
local Out = Chip.Outputs {
	Sorted = PortType.Array, Sum = PortType.Number, Highest = PortType.Number,
	Count = PortType.Number, Collected = PortType.Array,
}

local SAMPLE = { 7, 3, 12, 5 }
-- How many numbers the chip's own list keeps: the oldest goes first.
local KEPT = 16

local function study(list)
	if not list or #list == 0 then list = SAMPLE end
	-- An array may carry numbers, booleans, strings, vectors and entities: keep the numbers.
	local numbers, sum = {}, 0
	for _, value in ipairs(list) do
		if type(value) == "number" then
			table.insert(numbers, value)
			sum += value
		end
	end
	table.sort(numbers)
	-- An output sends a table when it is assigned.
	Out.Sorted.Value = numbers
	Out.Sum.Value, Out.Count.Value = sum, #numbers
	Out.Highest.Value = numbers[#numbers] or 0
end

local collected = {}
In.Add.Changed:Connect(function()
	table.insert(collected, In.Number.Value)
	if #collected > KEPT then table.remove(collected, 1) end
	-- unpack gives the items one by one, and the braces make a new table of them: a copy goes
	-- out, and the list the chip keeps working on stays its own.
	Out.Collected.Value = { unpack(collected) }
end)

-- An input gets a new table when its wire changes.
In.Numbers.Changed:Connect(study)
study(In.Numbers.Value)
```
