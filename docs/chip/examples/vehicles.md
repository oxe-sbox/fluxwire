# Examples: vehicles

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/vehicles`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Vehicles 1: Dashboard

```lua
--@name Vehicles 1: Dashboard
-- Step 1 of 3 in examples/vehicles. Shows: a vehicle of yours as a handle, and what it tells
-- while it drives.
-- Try it: spawn a car, place the chip anywhere and wire Text into a Text Screen. Then drive:
-- Speed is in units a second (negative backwards), Gear what the game counts, Driver who sits
-- at the wheel, and Overturned turns true when it lies on its roof.
-- A chip sees what the server lets it, by default its owner's things; Entities can be switched off.
-- Next: 2_lights switches the headlights when someone gets in.
local Out = Chip.Outputs {
	Speed = PortType.Number, Gear = PortType.Number, Engine = PortType.Boolean,
	Driver = PortType.String, Overturned = PortType.Boolean, Text = PortType.String,
}

-- Looking for a vehicle costs more than reading one: it happens only while the chip has none.
local SEARCH, EVERY = 3, 0.2
local car

local function find()
	local vehicles, why = Entities.Find(EntityType.Vehicle)
	if not vehicles then
		Out.Text.Value = `no search: {why.Name}`
		return nil
	end
	if #vehicles == 0 then Out.Text.Value = "spawn a car" end
	return vehicles[1]
end

while true do
	if not car or not car.IsValid then car = find() end
	if car then
		-- Driver is a player or an NPC; nil while nobody drives.
		local driver = car.Driver
		local who = driver and driver.Name or "nobody"
		local speed = math.round(car.ForwardSpeed)
		Out.Speed.Value, Out.Gear.Value, Out.Engine.Value = speed, car.Gear, car.EngineOn
		Out.Driver.Value, Out.Overturned.Value = driver and driver.Name or "", car.IsOverturned
		Out.Text.Value = table.concat({ car.Name, `{speed} u/s in gear {car.Gear}`, `{who} drives` }, "\n")
		task.wait(EVERY)
	else
		task.wait(SEARCH)
	end
end
```

## Vehicles 2: Lights

```lua
--@name Vehicles 2: Lights
-- Step 2 of 3 in examples/vehicles. Shows: the events of taking and leaving a seat, and a
-- vehicle's headlights switched by the chip.
-- Try it: spawn a car and get in: its headlights come on, the high beam with a true on High.
-- Get out and they go dark again. Seated counts who sits in something, Last says what happened.
-- The events come from Players and the lights need Physics: a server can switch both off.
-- Next: 3_bouncer reads who sits where and empties a seat.
local High = Chip.Input("High", PortType.Boolean)
local Out = Chip.Outputs { Seated = PortType.Number, Last = PortType.String }

local seated = 0

local function light(vehicle, on)
	-- A chair is a seat too, and no vehicle: only a Vehicle has headlights.
	if not vehicle:IsA(EntityType.Vehicle) then return end
	local lights = Headlights.Off
	if on then lights = if High.Value then Headlights.High else Headlights.Low end
	-- Refused for a vehicle that is not yours, and Failure.NotPossible for one without lights.
	local ok, why = vehicle:SetLights(lights)
	if not ok then print(`{vehicle.Name}: no lights, {why.Name}`) end
end

-- The seat is the chair, or what the seat is built into: a car's seat gives the car.
Players.EnteredSeat:Connect(function(player, seat)
	seated += 1
	Out.Seated.Value, Out.Last.Value = seated, `{player.Name} got into {seat.Name}`
	light(seat, true)
end)

Players.LeftSeat:Connect(function(player, seat)
	seated = math.max(seated - 1, 0)
	Out.Seated.Value, Out.Last.Value = seated, `{player.Name} left {seat.Name}`
	light(seat, false)
end)

-- The beam follows the wire for every vehicle someone drives right now.
High.Changed:Connect(function()
	for _, vehicle in ipairs(Entities.Find(EntityType.Vehicle) or {}) do
		if vehicle.Driver then light(vehicle, true) end
	end
end)
```

## Vehicles 3: Bouncer

```lua
--@name Vehicles 3: Bouncer
-- Step 3 of 3 in examples/vehicles. Shows: a seat as something chairs and vehicles both are,
-- who sits in it, and a seat emptied by the chip.
-- Try it: place the chip near chairs and cars of yours (within 500). Seats counts them, Taken
-- those in use, Sitters names who sits where. With a true on OwnerOnly everyone but you is put
-- out again; pulse Clear and every seat is emptied.
-- Eject needs the Physics library and works on your own seats: the seat is yours, so it needs
-- no PlayerControl.
local In = Chip.Inputs { OwnerOnly = PortType.Boolean, Clear = PortType.Trigger }
local Out = Chip.Outputs { Seats = PortType.Number, Taken = PortType.Number, Sitters = PortType.String }

local RADIUS, EVERY = 500, 1
local me = Entities.Self()

-- Everything near the chip that can be sat in. Capability.Seat asks what a thing can do,
-- whatever its type is: a chair has it, and so has a car.
local function seats()
	local found, why = Entities.FindInSphere(me.Position, RADIUS)
	if not found then return nil, why end
	local list = {}
	for _, entity in ipairs(found) do
		if entity:IsA(Capability.Seat) then table.insert(list, entity) end
	end
	return list
end

local function empty(seat)
	-- Failure.NotPossible while nobody sits there; refused for a seat that is not yours.
	local ok, why = seat:Eject()
	if not ok then print(`{seat.Name} not emptied: {why.Name}`) end
end

In.Clear.Changed:Connect(function()
	for _, seat in ipairs(seats() or {}) do
		if seat.IsOccupied then empty(seat) end
	end
end)

while true do
	local list, why = seats()
	if not list then
		print("no search:", why)
		return
	end
	local owner = Players.Owner()
	local taken, names = 0, {}
	for _, seat in ipairs(list) do
		if seat.IsOccupied then taken += 1 end
		-- Occupant is nil for an empty seat, and for someone the chip may not see.
		local sitter = seat.Occupant
		if sitter then
			table.insert(names, `{sitter.Name} in {seat.Name}`)
			-- Two handles of the same thing have the same Id.
			if In.OwnerOnly.Value and owner and sitter.Id ~= owner.Id then empty(seat) end
		end
	end
	Out.Seats.Value, Out.Taken.Value = #list, taken
	Out.Sitters.Value = table.concat(names, "\n")
	task.wait(EVERY)
end
```
