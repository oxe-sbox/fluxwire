# Examples: mesh

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/mesh`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Mesh 1: Pyramid

```lua
--@name Mesh 1: Pyramid
-- Step 1 of 3 in examples/mesh. Shows: a shape is built from corner points and shown by a hologram.
-- Try it: place the chip and an orange pyramid stands above it; Triangles says how many triangles
-- it is made of.
-- A mesh needs a hologram to be seen. Holograms are for admins only unless the server opens them,
-- and they go when the chip stops or is removed.
-- Next: 2_star builds its triangles with a helper and shows a flat shape from both sides.
local Triangles = Chip.Output("Triangles", PortType.Number)

-- Corners are measured from where the hologram will stand: the floor's four, and the tip above.
local a, b, c, d = Vector3(-20, -20, 0), Vector3(20, -20, 0), Vector3(20, 20, 0), Vector3(-20, 20, 0)
local tip = Vector3(0, 0, 40)

-- Every three points are a triangle. It is seen only from the side on which its corners run
-- counter-clockwise, so each one is listed the way it looks from outside the pyramid.
local pyramid = Mesh.Create({
	a, b, tip, b, c, tip, c, d, tip, d, a, tip, -- the four sides
	a, c, b, a, d, c, -- the floor, seen from below
})
Triangles.Value = pyramid.Triangles

-- FromMesh takes a mesh where Hologram.Create takes a model's path; refused, it gives nil and why.
local shown, why = Hologram.FromMesh(pyramid, Entities.Self().Position + Vector3(0, 0, 50))
if not shown then print("no hologram:", why) return end
shown:SetColor(Color.Orange)
```

## Mesh 2: Star

```lua
--@name Mesh 2: Star
-- Step 2 of 3 in examples/mesh. Shows: triangles added by a helper, a flat shape seen from both
-- sides, and a hologram that gets another mesh.
-- Try it: place the chip and a golden star turns above it. Set OneSided to true and the star is
-- built with one side only: it vanishes for half of every turn, which is why the helper lists
-- each triangle twice. Triangles says how many the mesh has.
-- A mesh needs a hologram to be seen. Holograms are for admins only unless the server opens them,
-- and they go when the chip stops or is removed.
-- Next: 3_terrain builds a larger mesh over several ticks and lets it move.
local OneSided = Chip.Input("OneSided", PortType.Boolean)
local Triangles = Chip.Output("Triangles", PortType.Number)

local POINTS = 5
local OUTER, INNER = 34, 14
local BEAT, TURN = 0.05, 120

-- The star's outline, upright: x runs sideways and z up, tips and notches in turn.
local outline = {}
for i = 0, POINTS * 2 - 1 do
	local angle = i * math.pi / POINTS
	local radius = i % 2 == 0 and OUTER or INNER
	outline[i + 1] = Vector3(math.sin(angle) * radius, 0, math.cos(angle) * radius)
end

local function build(bothSides)
	local points = {}
	-- The helper: one triangle, and the same again the other way round for the back.
	local function add(a, b, c)
		table.insert(points, a) table.insert(points, b) table.insert(points, c)
		if bothSides then
			table.insert(points, a) table.insert(points, c) table.insert(points, b)
		end
	end
	-- A fan: every edge of the outline with the middle.
	for i = 1, #outline do
		add(Vector3.Zero, outline[i], outline[i % #outline + 1])
	end
	return Mesh.Create(points)
end

local mesh = build(not OneSided.Value)
local star, why = Hologram.FromMesh(mesh, Entities.Self().Position + Vector3(0, 0, 80))
if not star then print("no hologram:", why) return end
star:SetColor(Color.FromBytes(255, 200, 40))
Triangles.Value = mesh.Triangles

-- SetMesh hands a mesh hologram another mesh: it stays where it is, with its colour and turn.
OneSided.Changed:Connect(function(oneSided)
	mesh = build(not oneSided)
	star:SetMesh(mesh)
	Triangles.Value = mesh.Triangles
end)

local yaw = 0
Chip.Every(BEAT, function(dt)
	yaw = (yaw + TURN * dt) % 360
	star:SetAngles(Angles(0, yaw, 0))
end)
```

## Mesh 3: Terrain

```lua
--@name Mesh 3: Terrain
-- Step 3 of 3 in examples/mesh. Shows: a larger mesh built row by row over several ticks, the same
-- hills from the same seed every time, and a wave that gives the hologram a new mesh again and again.
-- Try it: place the chip and a green patch of hills floats above it with a wave running through.
-- A number in Seed makes other hills, Calm set to true stops the wave. Triangles and Builds say
-- how large the mesh is and how often it was built.
-- A mesh needs a hologram to be seen. Holograms are for admins only unless the server opens them,
-- and they go when the chip stops or is removed.
local In = Chip.Inputs { Seed = PortType.Number, Calm = PortType.Boolean }
local Out = Chip.Outputs { Triangles = PortType.Number, Builds = PortType.Number }

-- 6 by 6 cells of two triangles are 72: a mesh takes 500, but every corner costs steps to make.
local CELLS, CELL = 6, 22
local HILL, WAVE = 16, 7
local WAVE_SPEED, WAVE_LENGTH = 2.5, 0.9
local REBUILD = 0.4

local half = CELLS * CELL / 2
local age, builds = 0, 0
local patch

-- The tables every build writes into: the hills' heights, the corners and the list of points.
-- They are made once and written over. A table that a script makes and drops still counts
-- against the chip's memory, so a loop that made new ones each round would fill it in under
-- a minute and stop the chip.
local hills, corners, points = {}, {}, {}
for row = 0, CELLS do
	hills[row], corners[row] = {}, {}
end

-- How high each corner of the grid stands. A generator with a seed draws the same numbers every
-- time, so a seed is a landscape that comes out the same again.
local function raise(seed)
	local random = Random(seed)
	for row = 0, CELLS do
		for column = 0, CELLS do
			hills[row][column] = random:Float(HILL)
		end
	end
end

-- The mesh for this moment. Each corner is made once and then used by up to six triangles: a
-- list of points may name the same Vector3 as often as it likes.
local function shape()
	local count = 0
	for row = 0, CELLS do
		for column = 0, CELLS do
			local wave = In.Calm.Value and 0 or math.sin(row * WAVE_LENGTH + age * WAVE_SPEED) * WAVE
			corners[row][column] = Vector3(row * CELL - half, column * CELL - half, hills[row][column] + wave)
		end
		if row > 0 then
			for column = 1, CELLS do
				local a, b = corners[row - 1][column - 1], corners[row][column - 1]
				local c, d = corners[row][column], corners[row - 1][column]
				-- Counter-clockwise seen from above: the patch has a top and no underside.
				points[count + 1], points[count + 2], points[count + 3] = a, b, c
				points[count + 4], points[count + 5], points[count + 6] = a, c, d
				count += 6
			end
		end
		-- A row a tick: the whole patch in one go would be a spike of steps, and a chip that
		-- spikes often is stopped. task.wait() without a number goes on at the next tick.
		task.wait()
	end
	return Mesh.Create(points)
end

raise(In.Seed.Value)
local first = shape()
local made, why = Hologram.FromMesh(first, Entities.Self().Position + Vector3(0, 0, 70))
if not made then print("no hologram:", why) return end
patch = made
patch:SetColor(Color.FromBytes(70, 170, 90))
Out.Triangles.Value = first.Triangles

In.Seed.Changed:Connect(function(seed)
	raise(seed)
end)

-- One loop builds and shows, so two builds never run side by side. A build takes a few ticks,
-- and the wait after it leaves most of the chip's steps unused.
while true do
	age += task.wait(REBUILD)
	local mesh = shape()
	patch:SetMesh(mesh)
	builds += 1
	Out.Builds.Value = builds
end
```
