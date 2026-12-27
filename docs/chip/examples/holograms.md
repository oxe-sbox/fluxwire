# Examples: holograms

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/holograms`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Holograms 1: Box

```lua
--@name Holograms 1: Box
-- Step 1 of 3 in examples/holograms. Shows: a hologram is made, tinted and removed again.
-- Try it: place the chip and a box stands above it; a pulse on Toggle takes it away or brings it back.
-- Holograms are for admins only unless the server opens them. They go when the chip stops or is removed.
-- Next: 2_spinner turns, tints and scales a hologram on a beat.
local Toggle = Chip.Input("Toggle", PortType.Trigger)
local Shown = Chip.Output("Shown", PortType.Boolean)

local box
local function show()
	-- A hologram is a model without a body. Its place is one in the world, so count from the chip.
	local made, why = Hologram.Create("models/dev/box.vmdl", Entities.Self().Position + Vector3(0, 0, 60))
	-- Refused, the call gives nil and why: Failure.NotAllowed, Failure.TooMany, Failure.NoModel.
	if not made then print("no hologram:", why) return end
	made:SetColor(Color.Cyan)
	box = made
end

Toggle.Changed:Connect(function()
	if box then box:Remove() box = nil else show() end
	Shown.Value = box ~= nil
end)

show()
Shown.Value = box ~= nil
```

## Holograms 2: Spinner

```lua
--@name Holograms 2: Spinner
-- Step 2 of 3 in examples/holograms. Shows: a hologram is turned, tinted and scaled on a beat.
-- Try it: place the chip and a small cube turns above it through the rainbow; wire a number into
-- Speed for another pace (degrees a second, negative turns the other way), Yaw says where it is.
-- Holograms are for admins only unless the server opens them. They go when the chip stops or is removed.
-- Next: 3_orbit keeps a ring of holograms in a table and moves a few of them each beat.
local Speed = Chip.Input("Speed", PortType.Number)
local Yaw = Chip.Output("Yaw", PortType.Number)

local BEAT = 0.05
local USUAL_SPEED = 90
-- The cube's scale, how far it swells and shrinks around that, and how fast.
local SIZE, BREATH, BREATH_SPEED = 0.5, 0.1, 2

local above = Entities.Self().Position + Vector3(0, 0, 70)
-- The fourth value is the scale: half the model's size along each of its axes.
local cube, why = Hologram.Create("models/dev/box.vmdl", above, Angles.Zero, Vector3(SIZE, SIZE, SIZE))
if not cube then print("no hologram:", why) return end

local yaw, age = 0, 0

-- Chip.Every hands over the seconds that really passed: moving by them keeps the pace even
-- when a beat comes late.
Chip.Every(BEAT, function(dt)
	-- An input nothing is wired into reads 0.
	local speed = Speed.Value ~= 0 and Speed.Value or USUAL_SPEED
	yaw = (yaw + speed * dt) % 360
	age += dt

	-- Each Set call answers true, or false and why; a hologram of the chip's own takes them all.
	cube:SetAngles(Angles(0, yaw, 0))
	cube:SetColor(Color.FromHsv(yaw, 1, 1))
	local size = SIZE + BREATH * math.sin(age * BREATH_SPEED)
	cube:SetScale(Vector3(size, size, size))
	Yaw.Value = math.round(yaw)
end)
```

## Holograms 3: Orbit

```lua
--@name Holograms 3: Orbit
-- Step 3 of 3 in examples/holograms. Shows: many holograms kept in a table and moved in a
-- pattern, a few each beat, so that the chip stays inside its steps.
-- Try it: place the chip and a ring of moons builds up around a sun above it, then circles and
-- bobs. Radius (units) and Speed (turns a minute) change the ring, a pulse on Reverse turns it
-- round, Moons counts what was made.
-- Holograms are for admins only unless the server opens them. They go when the chip stops or is removed.
local In = Chip.Inputs { Radius = PortType.Number, Speed = PortType.Number, Reverse = PortType.Trigger }
local Moons = Chip.Output("Moons", PortType.Number)

local COUNT = 10
local BEAT = 0.05
-- Moving a hologram costs steps. Half the ring a beat is smooth enough to the eye and half the
-- price; with a hundred moons the share would have to be smaller still.
local PER_BEAT = 5
local USUAL_RADIUS, USUAL_SPEED = 80, 8
local BOB = 14
-- The wait between two moons while the ring is built.
local BUILD_PAUSE = 0.15
local SPHERE = "models/dev/sphere.vmdl"

local center = Entities.Self().Position + Vector3(0, 0, 110)
local moons = {}
local phase, direction, turn = 0, 1, 0

local sun, why = Hologram.Create(SPHERE, center, Angles.Zero, Vector3(0.5, 0.5, 0.5))
if not sun then print("no hologram:", why) return end
sun:SetColor(Color.Yellow)

-- Where moon i belongs right now: its share of the circle plus how far the ring has turned.
local function place(i)
	local radius = In.Radius.Value > 0 and In.Radius.Value or USUAL_RADIUS
	local angle = phase + (i - 1) / COUNT * math.pi * 2
	return center + Vector3(math.cos(angle) * radius, math.sin(angle) * radius, math.sin(angle * 2) * BOB)
end

-- A server lets a player make only so many things a second, so the ring is built one moon at a
-- time. Failure.TooMany for one that came too soon is tried again; any other reason ends it.
local function build()
	while #moons < COUNT do
		local i = #moons + 1
		local moon, refused = Hologram.Create(SPHERE, place(i), Angles.Zero, Vector3(0.2, 0.2, 0.2))
		if moon then
			moon:SetColor(Color.FromHsv((i - 1) / COUNT * 360, 0.8, 1))
			moons[i] = moon
			Moons.Value = i
		elseif refused ~= Failure.TooMany then
			print("no moon:", refused)
			return
		end
		task.wait(BUILD_PAUSE)
	end
end

In.Reverse.Changed:Connect(function()
	direction = -direction
end)

-- The building runs as a task of its own, so the ring already turns while it grows.
task.spawn(build)

Chip.Every(BEAT, function(dt)
	local speed = In.Speed.Value ~= 0 and In.Speed.Value or USUAL_SPEED
	phase += direction * speed / 60 * math.pi * 2 * dt
	if #moons == 0 then return end

	-- Round and round the table, PER_BEAT moons at a time.
	for _ = 1, math.min(PER_BEAT, #moons) do
		turn = turn % #moons + 1
		moons[turn]:SetPosition(place(turn))
	end
end)
```
