# Examples: entities

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/entities`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Entities 1: What's near

```lua
--@name Entities 1: What's near
-- Step 1 of 3 in examples/entities. Shows: the chip as an object of the world, and what lies around it.
-- Try it: put props and FluxWire parts near the chip. Count is what lies within Radius (300 if
-- nothing is wired), Nearest names the closest, Parts counts the FluxWire parts among them and
-- Loose what is not frozen.
-- A chip sees what the server lets it, by default its owner's objects; Entities can be switched off.
-- Next: 2_ranger adds a ray that tells what lies in one direction.
local Radius = Chip.Input("Radius", PortType.Number)
local Count, Nearest = Chip.Output("Count", PortType.Number), Chip.Output("Nearest", PortType.String)
local Parts, Loose = Chip.Output("Parts", PortType.Number), Chip.Output("Loose", PortType.Number)

local DEFAULT_RADIUS, EVERY = 300, 0.5

-- The chip's own handle. Its Position is read anew each round: the chip may ride on something.
local me = Entities.Self()

while true do
	local radius = Radius.Value > 0 and Radius.Value or DEFAULT_RADIUS
	-- The nearest comes first; players and the chip itself are left out.
	local found, why = Entities.FindInSphere(me.Position, radius)
	if not found then
		print("no search:", why)
		return
	end
	local parts, loose = 0, 0
	for _, entity in ipairs(found) do
		-- IsA asks for a type, or for what an object can do whatever its type is.
		if entity:IsA(EntityType.Part) then parts += 1 end
		if entity:IsA(Capability.Physical) and not entity.Frozen then loose += 1 end
	end
	Count.Value, Parts.Value, Loose.Value = #found, parts, loose
	local first = found[1]
	Nearest.Value = first and `{first.Name}, {math.round(first.Position:Distance(me.Position))} away` or ""
	task.wait(EVERY)
end
```

## Entities 2: Ranger

```lua
--@name Entities 2: Ranger
-- Step 2 of 3 in examples/entities. Shows: a ray from the chip the way it points, and what a trace
-- tells about the first thing in its way.
-- Try it: move something in front of the chip, or turn what the chip sits on. Hit says whether
-- anything is within Range (500 if nothing is wired), Distance how far, What names it, Point is
-- where the ray stopped. Near pulses when something comes closer than Alarm.
-- A server can switch Entities off for chips: the trace is then refused, and the console says why.
-- Next: 3_remote_control adds reading and driving other FluxWire parts.
local In = Chip.Inputs { Range = PortType.Number, Alarm = PortType.Number }
local Out = Chip.Outputs {
	Hit = PortType.Boolean, Distance = PortType.Number, What = PortType.String,
	Point = PortType.Vector3, Near = PortType.Trigger,
}

local DEFAULT_RANGE, EVERY = 500, 0.1

local me = Entities.Self()
local wasNear = false

-- What was hit comes as a handle only if the chip may see it: the map and other players' things
-- are hit all the same, but stay nameless.
local function nameOf(trace)
	if not trace.Hit then return "" end
	return trace.Entity and trace.Entity.Name or "something"
end

while true do
	local range = In.Range.Value > 0 and In.Range.Value or DEFAULT_RANGE
	-- A direction is a vector one unit long: times the range, added to the start, it is the far end.
	local from = me.Position
	local trace, why = Entities.Trace(from, from + me.Angles.Forward * range)
	if not trace then
		print("no trace:", why)
		return
	end

	-- Without a hit Position is the far end of the ray, so Distance is then the range.
	local distance = trace.Position:Distance(from)
	Out.Hit.Value = trace.Hit
	Out.Distance.Value = math.round(distance, 1)
	Out.What.Value = nameOf(trace)
	Out.Point.Value = trace.Position

	-- One pulse for the moment something comes close, not one for every look while it stays.
	local near = trace.Hit and distance < In.Alarm.Value
	if near and not wasNear then Out.Near:Pulse() end
	wasNear = near
	task.wait(EVERY)
end
```

## Entities 3: Remote control

```lua
--@name Entities 3: Remote control
-- Step 3 of 3 in examples/entities. Shows: reading and driving the owner's other FluxWire parts
-- without a single wire.
-- Try it: place a few Lamps and a Button or two, and wire nothing. While any of your buttons is on,
-- all your lamps are lit; a true on All lights them too. A true on Chase lets one light run along
-- them instead. Lamps and Buttons count what was found, Lit how many lamps are on. A lamp whose On
-- a wire feeds cannot be driven, the wire wins: Refused counts those.
-- A server can switch Entities off for chips: the search is then refused, and Status says why.
local In = Chip.Inputs { All = PortType.Boolean, Chase = PortType.Boolean }
local Out = Chip.Outputs {
	Lamps = PortType.Number, Buttons = PortType.Number, Lit = PortType.Number,
	Refused = PortType.Number, Status = PortType.String,
}

-- A part's Name is its kind, as the spawn menu calls it.
local LAMP, BUTTON = "Lamp", "Button"
-- Parts come and go: looking for them costs more than reading them, so it happens less often.
local SEARCH, STEP = 3, 0.15

local lamps, buttons = {}, {}
-- What each lamp was last told, by its Id: a lamp is told again only when that changes.
local told = {}
-- Why a lamp could not be told, by its Id: it is left alone until the next search.
local refused = {}
local runner = 0

local function search()
	-- Every FluxWire part the chip may see, the chip itself among them.
	local parts, why = Entities.Find(EntityType.Part)
	if not parts then
		lamps, buttons = {}, {}
		Out.Status.Value = `no search: {why}`
		return
	end
	lamps, buttons = {}, {}
	for _, part in ipairs(parts) do
		if part.Name == LAMP then table.insert(lamps, part) end
		if part.Name == BUTTON then table.insert(buttons, part) end
	end
	-- A wire may have been taken off since: every lamp gets a new chance.
	refused = {}
	Out.Lamps.Value, Out.Buttons.Value = #lamps, #buttons
	Out.Status.Value = if #lamps == 0 then "place a Lamp" else "ok"
end

-- Output gives nil and the reason for a part that is gone; that reads as not pressed here.
local function anyButtonOn()
	for _, button in ipairs(buttons) do
		if button:Output("On") then return true end
	end
	return false
end

local function tell(lamp, on)
	if refused[lamp.Id] or told[lamp.Id] == on then return end
	local ok, why = lamp:SetInput("On", on)
	if ok then
		told[lamp.Id] = on
		return
	end
	-- NoInput: a wire feeds that input. Anything else: the lamp is gone, the next search drops it.
	refused[lamp.Id] = why
end

local function drive()
	local all = In.All.Value or anyButtonOn()
	if In.Chase.Value and #lamps > 0 then runner = runner % #lamps + 1 end
	local lit, wired = 0, 0
	for i, lamp in ipairs(lamps) do
		local on = if In.Chase.Value then i == runner else all
		tell(lamp, on)
		if told[lamp.Id] then lit += 1 end
		if refused[lamp.Id] == Failure.NoInput then wired += 1 end
	end
	Out.Lit.Value, Out.Refused.Value = lit, wired
end

-- The search runs as a task of its own, so its pace is not the pace of the lamps.
task.spawn(function()
	while true do
		search()
		task.wait(SEARCH)
	end
end)

while true do
	drive()
	task.wait(STEP)
end
```
