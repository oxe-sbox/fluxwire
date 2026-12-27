# Examples: physics

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/physics`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Physics 1: What it weighs

```lua
--@name Physics 1: What it weighs
-- Step 1 of 3 in examples/physics. Shows: what the body of a prop tells: its mass, whether it
-- is frozen, whether gravity pulls on it, and how fast it moves and turns.
-- Try it: put a prop of yours near the chip (within 200) and unfreeze it. Mass is in kg, Speed
-- in units a second, Turning in degrees a second. A frozen prop has no mass to read: Mass is 0
-- until it is let go.
-- A chip sees what the server lets it, by default its owner's things; Entities can be switched off.
-- Next: 2_feather changes what the body is like.
local Out = Chip.Outputs {
	Name = PortType.String, Mass = PortType.Number, Frozen = PortType.Boolean,
	Gravity = PortType.Boolean, Speed = PortType.Number, Turning = PortType.Number,
}

local RADIUS, EVERY = 200, 0.25
local me = Entities.Self()

-- The nearest prop: FindInSphere gives the nearest first. A FluxWire part has a body too, and
-- is left alone here.
local function nearestProp()
	local found, why = Entities.FindInSphere(me.Position, RADIUS)
	if not found then return nil, why end
	for _, entity in ipairs(found) do
		if entity:IsA(EntityType.Prop) then return entity end
	end
	return nil
end

-- A vector's Length is how fast, whatever the direction.
local function rate(vector)
	return vector and math.round(vector.Length) or 0
end

while true do
	local prop, why = nearestProp()
	if why then
		print("no search:", why)
		return
	end
	if prop then
		Out.Name.Value, Out.Frozen.Value, Out.Gravity.Value = prop.Name, prop.Frozen, prop.HasGravity
		Out.Mass.Value = math.round(prop.Mass or 0)
		Out.Speed.Value, Out.Turning.Value = rate(prop.Velocity), rate(prop.AngularVelocity)
	else
		Out.Name.Value = ""
	end
	task.wait(EVERY)
end
```

## Physics 2: Feather

```lua
--@name Physics 2: Feather
-- Step 2 of 3 in examples/physics. Shows: a body changed by the chip: how much gravity pulls
-- on it, how strongly its movement is slowed, and what it weighs.
-- Try it: put a loose prop of yours near the chip (within 200). Gravity sets how much of the
-- world's gravity pulls on it: 1 as usual, 0.2 a feather, -0.1 rises slowly. A true on Float
-- switches gravity off and slows the prop down, so it hangs where it is. Mass sets its weight
-- in kg; 0 gives it what its model weighs. Status says what the prop is like now, or what
-- was refused.
-- All of it needs the Physics library and works on your own things.
-- Next: 3_kicker pushes.
local In = Chip.Inputs { Gravity = PortType.Number, Float = PortType.Boolean, Mass = PortType.Number }
local Out = Chip.Outputs { Name = PortType.String, Status = PortType.String }

local RADIUS, EVERY = 200, 2
-- How strongly a floating prop is slowed, of 100 at most.
local FLOAT_DAMPING = 4
local me = Entities.Self()
-- How each prop was slowed before the chip touched it, by its Id.
local dampingBefore = {}

local function nearestProp()
	local found, why = Entities.FindInSphere(me.Position, RADIUS)
	if not found then return nil, why end
	for _, entity in ipairs(found) do
		if entity:IsA(EntityType.Prop) then return entity end
	end
	return nil
end

-- Every change answers true, or false and why. The first refusal of a round is kept.
local refusal
local function note(ok, why)
	if not ok and not refusal then refusal = why.Name end
end

local function apply()
	local prop, why = nearestProp()
	if why then
		Out.Status.Value = `no search: {why.Name}`
		return
	end
	if not prop then
		Out.Name.Value, Out.Status.Value = "", "put a prop of yours near the chip"
		return
	end
	if not dampingBefore[prop.Id] then
		dampingBefore[prop.Id] = { prop.LinearDamping or 0, prop.AngularDamping or 0 }
	end

	refusal = nil
	if In.Float.Value then
		-- Without gravity a thing drifts on for ever where a push left it: damping brings it to rest.
		note(prop:SetHasGravity(false))
		note(prop:SetDamping(FLOAT_DAMPING, FLOAT_DAMPING))
	else
		note(prop:SetHasGravity(true))
		note(prop:SetDamping(unpack(dampingBefore[prop.Id])))
		-- The scale counts only while gravity is on. Nothing wired reads 0, taken as 1 here.
		note(prop:SetGravityScale(if In.Gravity.Value == 0 then 1 else In.Gravity.Value))
	end
	note(prop:SetMass(math.max(In.Mass.Value, 0)))

	Out.Name.Value = prop.Name
	Out.Status.Value = refusal or `gravity x{prop.GravityScale}, {math.round(prop.Mass or 0)} kg`
end

In.Gravity.Changed:Connect(apply)
In.Float.Changed:Connect(apply)
In.Mass.Changed:Connect(apply)
-- A prop put there later is found by itself.
Chip.Every(EVERY, apply)
```

## Physics 3: Kicker

```lua
--@name Physics 3: Kicker
-- Step 3 of 3 in examples/physics. Shows: pushes. An impulse, which a body's mass resists, at
-- its middle or at a point so that it turns too, and a spin set directly.
-- Try it: put loose props of yours near the chip (within 300). Pulse Kick: each is pushed up
-- and away from the chip, a heavy one as far as a light one, because the push grows with its
-- mass. Pulse Flick: the same push above its middle, so it tumbles. Pulse Spin: they turn
-- around the upright axis, Rate degrees a second (180 if nothing is wired). Props counts what
-- is in reach, Kicked the pushes that were taken.
-- Pushing needs the Physics library and works on your own things. A frozen prop takes no push.
local In = Chip.Inputs {
	Kick = PortType.Trigger, Flick = PortType.Trigger, Spin = PortType.Trigger, Rate = PortType.Number,
}
local Out = Chip.Outputs { Props = PortType.Number, Kicked = PortType.Number, Status = PortType.String }

local RADIUS = 300
-- The speed a kick gives, in units a second, and how far above the middle a flick lands.
local SPEED, OFF_CENTRE = 300, 20
local USUAL_RATE = 180
local me = Entities.Self()
local kicked = 0

-- Does the same to every prop near the chip; push answers true, or false and why.
local function each(push)
	local found, why = Entities.FindInSphere(me.Position, RADIUS)
	if not found then
		Out.Status.Value = `no search: {why.Name}`
		return
	end
	local props = 0
	for _, entity in ipairs(found) do
		if entity:IsA(EntityType.Prop) then
			props += 1
			local ok, reason = push(entity)
			if ok then
				kicked += 1
			else
				Out.Status.Value = `{entity.Name}: {reason.Name}`
			end
		end
	end
	Out.Props.Value, Out.Kicked.Value = props, kicked
end

-- An impulse is mass times the speed it gives: scaled by the mass, every prop leaves as fast.
-- Mass is nil for a frozen prop, which takes no push anyway.
local function impulse(prop)
	local away = (prop.Position - me.Position):WithZ(0).Normal
	return (away + Vector3.Up).Normal * SPEED * (prop.Mass or 0)
end

In.Kick.Changed:Connect(function()
	each(function(prop) return prop:ApplyImpulse(impulse(prop)) end)
end)

In.Flick.Changed:Connect(function()
	-- With a position, a point of the world, the push lands there and turns the thing as well.
	each(function(prop) return prop:ApplyImpulse(impulse(prop), prop.Position + Vector3.Up * OFF_CENTRE) end)
end)

In.Spin.Changed:Connect(function()
	local rate = if In.Rate.Value == 0 then USUAL_RATE else In.Rate.Value
	-- A turning speed is degrees a second around each axis of the world.
	each(function(prop) return prop:SetAngularVelocity(Vector3(0, 0, rate)) end)
end)
```
