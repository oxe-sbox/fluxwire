# Examples: props

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/props`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Props 1: Spawn box

```lua
--@name Props 1: Spawn box
-- Step 1 of 3 in examples/props. Shows: a prop is made, frozen in the air or left to fall.
-- Try it: place the chip and a crate hangs in the air beside it; set Drop to true and it falls.
-- Making props is for admins only unless the server opens it. Props go when the chip stops or is removed.
-- Next: 2_launcher makes a prop on every pulse, throws it and removes it again.
local Drop = Chip.Input("Drop", PortType.Boolean)
local Out = Chip.Outputs { Mass = PortType.Number, Frozen = PortType.Boolean }

local MODEL = "models/citizen_props/crate01.vmdl"
-- A prop is a real object with a body, as if a player had spawned it. The fourth value freezes
-- it: frozen it stays where it was made, otherwise it falls at once.
local crate, why = Prop.Create(MODEL, Entities.Self().Position + Vector3(0, 60, 80), Angles(0, 30, 0), not Drop.Value)
-- Refused, the call gives nil and why: Failure.NotAllowed, Failure.TooMany, Failure.NoModel.
if not crate then print("no prop:", why) return end

local function report()
	Out.Frozen.Value = crate.Frozen
	-- A frozen prop has no mass to read: Mass is nil until it is let go.
	Out.Mass.Value = math.round(crate.Mass or 0)
end

Drop.Changed:Connect(function(drop)
	crate:SetFrozen(not drop)
	report()
end)
report()
```

## Props 2: Launcher

```lua
--@name Props 2: Launcher
-- Step 2 of 3 in examples/props. Shows: props made on a pulse, pushed with SetVelocity and
-- AddVelocity, set spinning, freed from gravity, and removed again after some seconds.
-- Try it: pulse Fire and a beach ball is thrown up and away from the chip; Power sets how hard
-- (units a second). Pulse Kick and every ball in the air gets a push upwards. A true on Float
-- switches gravity off for the balls: they drift where the throw sent them. Flying counts the
-- balls, Speed is how fast the newest one moves.
-- Making props is for admins only unless the server opens it. Props go when the chip stops or is removed.
-- Next: 3_tower builds something from many props, one at a time, and takes it down again.
local In = Chip.Inputs {
	Fire = PortType.Trigger, Power = PortType.Number, Kick = PortType.Trigger, Float = PortType.Boolean,
}
local Out = Chip.Outputs { Flying = PortType.Number, Speed = PortType.Number }

local BALL = "models/citizen_props/beachball.vmdl"
local USUAL_POWER = 450
local KICK = 350
-- Degrees a second a ball turns around the upward axis as it flies.
local SPIN = 360
-- Seconds a ball stays in the world, and seconds between two looks at the newest one.
local LIFE, REPORT = 4, 0.1

local chip = Entities.Self()
local muzzle = chip.Position + Vector3(0, 0, 40)
-- Up, and a little the way the chip points.
local aim = (Vector3.Up + chip.Angles.Forward * 0.4).Normal
local balls = {}
local flying, newest = 0, nil

In.Fire.Changed:Connect(function()
	local ball, why = Prop.Create(BALL, muzzle)
	-- Too many at once, or too many in all, and the server says no: this pulse is skipped.
	if not ball then print("no ball:", why) return end

	local power = In.Power.Value > 0 and In.Power.Value or USUAL_POWER
	-- SetVelocity is the speed from now on, whatever it was before.
	ball:SetVelocity(aim * power)
	-- A turning speed is degrees a second around each axis of the world.
	ball:SetAngularVelocity(Vector3(0, 0, SPIN))
	-- A new ball has gravity; HasGravity reads back what SetHasGravity set.
	if In.Float.Value then ball:SetHasGravity(false) end
	balls[ball] = true
	flying += 1
	newest = ball

	-- A handler is a task of its own and may wait: this one lives as long as its ball.
	task.wait(LIFE)
	ball:Remove()
	balls[ball] = nil
	flying -= 1
end)

In.Kick.Changed:Connect(function()
	-- AddVelocity is a push on top of what the prop is doing already.
	for ball in pairs(balls) do ball:AddVelocity(Vector3.Up * KICK) end
end)

In.Float.Changed:Connect(function()
	for ball in pairs(balls) do ball:SetHasGravity(not In.Float.Value) end
end)

Chip.Every(REPORT, function()
	Out.Flying.Value = flying
	-- A removed prop is no longer valid, and its members give nil.
	Out.Speed.Value = newest and newest.IsValid and math.round(newest.Velocity.Length) or 0
end)
```

## Props 3: Tower

```lua
--@name Props 3: Tower
-- Step 3 of 3 in examples/props. Shows: something built from many props, one at a time, watched
-- while it stands and taken down again.
-- Try it: pulse Build and a tower of crates grows beside the chip, each one set down on the last.
-- Pulse Topple and the tower gets a shove that tips it over; pulse Smash and the top crate breaks
-- into its pieces; pulse Reset and every crate is removed.
-- Floors (1 to 8, 6 if nothing is wired) says how high. Crates counts what stands in the world,
-- Standing is true while the top crate is still up there.
-- Making props is for admins only unless the server opens it. Props go when the chip stops or is removed.
local In = Chip.Inputs {
	Build = PortType.Trigger, Topple = PortType.Trigger, Smash = PortType.Trigger,
	Reset = PortType.Trigger, Floors = PortType.Number,
}
local Out = Chip.Outputs { Crates = PortType.Number, Standing = PortType.Boolean }

local CRATE = "models/citizen_props/crate01.vmdl"
-- How far apart crates of this model come to rest on each other.
local CRATE_HEIGHT = 38
local USUAL_FLOORS, MOST_FLOORS = 6, 8
-- A server lets a player make only so many things a second, and a crate needs a moment to
-- come to rest before the next one lands on it.
local PAUSE = 0.35
local DROP = 4
local TWIST = 20
local SHOVE = 320
-- Seconds between two looks at the top crate.
local WATCH = 0.25

local chip = Entities.Self()
local base = chip.Position + chip.Angles.Forward * 90
local crates = {}
local builder

local function report()
	Out.Crates.Value = #crates
end

local function clear()
	-- A build that is still running would go on setting crates down: stop it first.
	if builder then task.cancel(builder) builder = nil end
	for _, crate in ipairs(crates) do crate:Remove() end
	crates = {}
	report()
end

local function build()
	local floors = In.Floors.Value > 0 and math.clamp(math.round(In.Floors.Value), 1, MOST_FLOORS) or USUAL_FLOORS
	while #crates < floors do
		local floor = #crates
		-- Not frozen, and a little above the one below: it settles there by its own weight.
		local at = base + Vector3(0, 0, floor * CRATE_HEIGHT + DROP)
		local crate, why = Prop.Create(CRATE, at, Angles(0, floor * TWIST, 0))
		if crate then
			crate:SetColor(Color.FromHsv(30 + floor * 12, 0.5, 1))
			table.insert(crates, crate)
			report()
		elseif why ~= Failure.TooMany then
			-- Not allowed, or no such model: waiting will not change that.
			print("no crate:", why)
			break
		end
		-- After Failure.TooMany the same floor is tried again once the pause is over.
		task.wait(PAUSE)
	end
	builder = nil
end

In.Build.Changed:Connect(function()
	clear()
	-- task.spawn hands back the task, which is what task.cancel needs.
	builder = task.spawn(build)
end)

In.Reset.Changed:Connect(clear)

In.Topple.Changed:Connect(function()
	-- One push on the lowest crate would be eaten by the weight on top of it. A shove that grows
	-- with the height tips the tower. A velocity is a speed and not a force: mass plays no part.
	for floor, crate in ipairs(crates) do
		crate:AddVelocity(chip.Angles.Forward * SHOVE * floor / #crates)
	end
end)

In.Smash.Changed:Connect(function()
	local top = crates[#crates]
	if not top then return end
	-- Break is what enough damage would do. The handle is gone with the prop, so it leaves the
	-- list; a prop that cannot break stays, with Failure.NotPossible.
	local ok, why = top:Break()
	if ok then
		table.remove(crates)
		report()
	else
		print("not broken:", why)
	end
end)

-- Watching: the tower stands while its top crate is near the height it was set down at.
Chip.Every(WATCH, function()
	local top = crates[#crates]
	if not top then Out.Standing.Value = false return end
	local height = top.Position.z - base.z
	Out.Standing.Value = height > (#crates - 1) * CRATE_HEIGHT - CRATE_HEIGHT / 2
end)

-- Every prop a chip made goes with the chip: taking the chip away is a Reset as well.
```
