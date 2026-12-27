# Examples: values

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/values`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Values 1: Vectors

```lua
--@name Values 1: Vectors
-- Step 1 of 3 in examples/values. Shows: Vector3, a point or a direction, and the maths between two.
-- Try it: place the chip and walk around it. Distance says how far away you are, Direction
-- points from the chip to you, Near is true within 150 units. Wire Distance into a Display and
-- Near into a Lamp.
-- Next: 2_colors_and_angles has the other two values with maths of their own.
local Distance = Chip.Output("Distance", PortType.Number)
local Direction = Chip.Output("Direction", PortType.Vector3)
local Near = Chip.Output("Near", PortType.Boolean)

local NEAR, EVERY = 150, 0.2
local chip = Entities.Self()

while true do
	-- The owner as a handle; nil while they are not in the game.
	local owner = Players.Owner()
	if owner then
		-- A point minus a point is the way from one to the other.
		local way = owner.Position - chip.Position
		Distance.Value = math.round(way.Length)
		-- Normal is the same direction with a length of 1: where, without how far.
		Direction.Value = way.Normal
		Near.Value = way.Length < NEAR
	end
	task.wait(EVERY)
end
```

## Values 2: Colors and angles

```lua
--@name Values 2: Colors and angles
-- Step 2 of 3 in examples/values. Shows: Color and Angles, values that are made, changed and
-- compared like a Vector3, each with maths of its own.
-- Try it: place the chip: it runs through the rainbow, tints itself and writes the colour to
-- Hex. Speed is the degrees of hue a second (60 if nothing is wired). Yaw is the way you face
-- in degrees, Aimed is true while you look at the chip. The console shows a few more.
-- Next: 3_random draws numbers, and the same ones again when asked to.
local Speed = Chip.Input("Speed", PortType.Number)
local Hex = Chip.Output("Hex", PortType.String)
local Yaw = Chip.Output("Yaw", PortType.Number)
local Aimed = Chip.Output("Aimed", PortType.Boolean)

local BEAT, USUAL_SPEED = 0.1, 60
-- How close to 1 the dot product has to be for "looks at the chip": 0.95 is within 18 degrees.
local AIMED = 0.95
local chip = Entities.Self()

-- A colour's parts run from 0 to 1; FromBytes takes them from 0 to 255 as colour pickers do.
local orange = Color.FromBytes(255, 128, 0)
-- A value is never changed in place: each of these gives a new colour and leaves orange.
print(orange.Hex, orange:Lighten(0.5).Hex, orange:Darken(0.5).Hex, Color.Lerp(orange, Color.Blue, 0.5).Hex)
print(orange.r, orange.b, orange:WithAlpha(0.5).a)
-- Angles are pitch, yaw and roll in degrees. Forward is the direction they look in: a yaw of
-- 0 looks along x, and a negative pitch looks up.
local turned = Angles(0, 90, 0):WithYaw(180)
print(turned.yaw, Angles(0, 0, 0).Forward, math.round(Angles(-45, 0, 0).Forward.z, 2))

local hue, refused = 0, false
while true do
	-- A colour from its place on the colour wheel: 0 is red, 120 green, 240 blue.
	local colour = Color.FromHsv(hue, 1, 1)
	Hex.Value = colour.Hex
	-- Like every call that changes the world it can be refused, and then says why. Said once:
	-- a print in every round of a loop floods the console.
	local ok, why = chip:SetColor(colour)
	if not ok and not refused then print("the chip keeps its colour:", why) end
	refused = not ok

	local owner = Players.Owner()
	if owner then
		-- A player's angles are where they look.
		local view = owner.Angles
		Yaw.Value = math.round(view.yaw)
		-- Two directions of length 1 have a dot product of 1 when they agree and 0 at a right
		-- angle: here the way the owner looks against the way from their eyes to the chip.
		local toChip = (chip.Position - owner.EyePosition).Normal
		Aimed.Value = view.Forward:Dot(toChip) > AIMED
	end

	-- task.wait gives back the seconds that really passed, so the speed holds on a slow server.
	local speed = if Speed.Value ~= 0 then Speed.Value else USUAL_SPEED
	hue = (hue + speed * task.wait(BEAT)) % 360
end
```

## Values 3: Random

```lua
--@name Values 3: Random
-- Step 3 of 3 in examples/values. Shows: Random(seed), a generator that draws the same
-- numbers every time it is given the same seed, and what it draws besides plain numbers.
-- Try it: wire Map into a Text Screen's Text, a Dial into Seed and a Button into Surprise.
-- Every Seed has its own treasure island, and the same one each time you come back to it;
-- Surprise draws one nobody has seen. Crew is who digs in which order, Find what they dig up.
local Seed = Chip.Input("Seed", PortType.Number)
local Surprise = Chip.Input("Surprise", PortType.Trigger)
local Map = Chip.Output("Map", PortType.String)
local Crew = Chip.Output("Crew", PortType.String)
local Find = Chip.Output("Find", PortType.String)

local WIDTH, HEIGHT = 20, 8
local SEA, SAND, GRASS, HILL, CROSS = "~", ".", ",", "^", "X"
-- The height each kind of land begins at, and how far the noise moves a height up or down.
local SAND_FROM, GRASS_FROM, HILL_FROM, NOISE = 0.2, 0.4, 0.7, 0.15
-- The island reaches this share of the map's width and height from its middle.
local REACH = 0.4
local CREW = { "Ann", "Bo", "Cy", "Di" }
local FINDS = { "gold", "a map", "old boots", "a bottle", "nothing" }
local TRIES = 30

-- Counts the islands begun. Drawing one takes several ticks, so a new seed can arrive while
-- the last island is still being drawn: the older drawing then gives up.
local begun = 0

-- How high the land is at a cell: 1 at the island's middle, falling off to the sea, with a
-- little noise so that no coast is a clean oval.
local function height(random, x, y, middleX, middleY)
	local dx, dy = (x - middleX) / (WIDTH * REACH), (y - middleY) / (HEIGHT * REACH)
	-- Float(min, max) is any number between the two.
	return 1 - math.sqrt(dx * dx + dy * dy) + random:Float(-NOISE, NOISE)
end

local function draw(random)
	begun += 1
	local mine = begun
	local map = Grid.Create(WIDTH, HEIGHT, SEA)

	-- Gaussian draws around a middle and mostly close to it: the island lies near the centre
	-- of the map, seldom far off.
	local middleX, middleY = random:Gaussian((WIDTH + 1) / 2, 2), random:Gaussian((HEIGHT + 1) / 2, 1)
	for y = 1, HEIGHT do
		for x = 1, WIDTH do
			local h = height(random, x, y, middleX, middleY)
			if h > HILL_FROM then
				map:Set(x, y, HILL)
			elseif h > GRASS_FROM then
				map:Set(x, y, GRASS)
			elseif h > SAND_FROM then
				map:Set(x, y, SAND)
			end
		end
		-- A row a tick keeps the chip inside its budget (examples/language/3_budget_and_errors).
		task.wait()
		if mine ~= begun then return end
	end

	-- Int(min, max) is a whole number, both ends included. The cross goes on dry land.
	for _ = 1, TRIES do
		local x, y = random:Int(1, WIDTH), random:Int(1, HEIGHT)
		if map:Get(x, y) ~= SEA then
			map:Set(x, y, CROSS)
			break
		end
	end

	-- Shuffle puts a list into a random order in place, so the crew is copied first.
	local crew = table.copy(CREW)
	random:Shuffle(crew)
	Map.Value = map.Text
	Crew.Value = table.concat(crew, ", ")
	-- FromList picks one item, each as likely as the next.
	Find.Value = random:FromList(FINDS)

	-- A clone draws what the original will draw next, without using it up.
	local twin = random:Clone()
	print(`{Find.Value} for {crew[1]}; the next die is {twin:Int(1, 6)} and stays {random:Int(1, 6)}`)
end

-- With a seed: the same island every time. An unwired Seed is 0, a seed like any other.
Seed.Changed:Connect(function(seed)
	draw(Random(seed))
end)

-- Without a seed: different every time.
Surprise.Changed:Connect(function()
	draw(Random())
end)

draw(Random(Seed.Value))
```
