# Chip cookbook

Ten short scripts to copy into the chip editor and change.
Each one is complete: paste it into a new tab, place the chip and wire it as "Try it" says.

## Contents

| Recipe | Shows | Needs from the host |
|---|---|---|
| [Toggle with a button](#toggle-with-a-button) | Trigger inputs and state | Nothing |
| [Blinker](#blinker) | A loop that waits | Nothing |
| [Nearest player](#nearest-player) | Reading players | Players |
| [Kicker](#kicker) | Pushing props | Entities, Physics |
| [Spinning cube](#spinning-cube) | A hologram on a beat | Hologram, Physics |
| [Level meter](#level-meter) | Drawing on a Chip Screen | Nothing |
| [Lamp driver](#lamp-driver) | Driving a part through a Link input | Nothing |
| [Blast meter](#blast-meter) | An event of the world | Entities |
| [Car dashboard](#car-dashboard) | Reading a vehicle | Entities |
| [Chat door](#chat-door) | Chat commands and a timer | Chat, Players |

The last column names the libraries the host must leave switched on for chips. Holograms are for admins only until the host opens them. See [what the host allows](README.md#what-the-host-allows).

## Toggle with a button

Every pulse on Press flips On, and Flips counts how often.

```lua
--@name Toggle

local Press = Chip.Input("Press", PortType.Trigger)
local Reset = Chip.Input("Reset", PortType.Trigger)
local On = Chip.Output("On", PortType.Boolean)
local Flips = Chip.Output("Flips", PortType.Number)

local on, flips = false, 0

local function show()
	On.Value = on
	Flips.Value = flips
end

-- A trigger carries nothing worth reading: its Changed is the pulse itself.
Press.Changed:Connect(function()
	on = not on
	flips += 1
	show()
end)

Reset.Changed:Connect(function()
	on, flips = false, 0
	show()
end)

show()
```

Try it: wire a Button into Press, another into Reset, and On into a Lamp. Each press of the first button switches the lamp.

## Blinker

Light blinks while On is true, at the pace Seconds sets.

```lua
--@name Blinker

local On = Chip.Input("On", PortType.Boolean)
local Seconds = Chip.Input("Seconds", PortType.Number)
local Light = Chip.Output("Light", PortType.Boolean)
local Blinks = Chip.Output("Blinks", PortType.Number)

local USUAL_SECONDS = 0.5
local lit, blinks = false, 0

-- This loop keeps the script running for as long as the chip lives. The wait in it is
-- what makes that cheap: while a chip waits it costs nothing.
while true do
	lit = On.Value and not lit
	Light.Value = lit
	if lit then
		blinks += 1
		Blinks.Value = blinks
	end
	-- An input nothing is wired into reads 0: then the usual pace holds.
	local seconds = if Seconds.Value > 0 then Seconds.Value else USUAL_SECONDS
	task.wait(seconds)
end
```

Try it: wire a Button in toggle mode into On and Light into a Lamp. A Dial wired into Seconds changes the pace.

## Nearest player

Names the player closest to the chip, with their distance and health.

```lua
--@name Nearest player

local Out = Chip.Outputs {
	Name = PortType.String, Distance = PortType.Number,
	Health = PortType.Number, Near = PortType.Boolean,
}

local NEAR, EVERY = 150, 0.25
local chip = Entities.Self()

while true do
	-- A refused call gives nil and the reason, here Failure.NotAllowed.
	local players, why = Players.All()
	if not players then
		print("no players:", why)
		return
	end

	local nearest, best = nil, math.huge
	for _, player in ipairs(players) do
		-- A handle is read like a table: Name, Health, Position and more.
		local distance = player.Position:Distance(chip.Position)
		if distance < best then nearest, best = player, distance end
	end

	if nearest then
		Out.Name.Value, Out.Distance.Value = nearest.Name, math.round(best)
		Out.Health.Value = math.round(nearest.Health)
		Out.Near.Value = best < NEAR
	else
		Out.Name.Value, Out.Near.Value = "", false
	end
	task.wait(EVERY)
end
```

Try it: wire Name into a Text Screen and Near into a Lamp, then walk towards the chip. The lamp comes on within 150 units.

## Kicker

A pulse on Kick pushes every loose prop of yours near the chip up and away.

```lua
--@name Kicker

local Kick = Chip.Input("Kick", PortType.Trigger)
local Out = Chip.Outputs { Props = PortType.Number, Status = PortType.String }

local RADIUS, SPEED = 300, 300
local me = Entities.Self()

Kick.Changed:Connect(function()
	local found, why = Entities.FindInSphere(me.Position, RADIUS)
	if not found then
		Out.Status.Value = `no search: {why.Name}`
		return
	end

	local props = 0
	for _, entity in ipairs(found) do
		-- A FluxWire part has a body too, and is left alone here.
		if not entity:IsA(EntityType.Prop) then continue end
		props += 1
		-- An impulse is mass times the speed it gives: scaled by the mass, every prop
		-- leaves as fast. Mass is nil for a frozen prop, which takes no push anyway.
		local away = (entity.Position - me.Position):WithZ(0).Normal
		local impulse = (away + Vector3.Up).Normal * SPEED * (entity.Mass or 0)
		local ok, reason = entity:ApplyImpulse(impulse)
		if not ok then Out.Status.Value = `{entity.Name}: {reason.Name}` end
	end
	Out.Props.Value = props
end)
```

Try it: put a few unfrozen props of yours within 300 units of the chip and wire a Button into Kick. Props counts what was in reach.

## Spinning cube

A small cube turns above the chip and runs through the rainbow.

```lua
--@name Spinning cube

local Speed = Chip.Input("Speed", PortType.Number)
local Yaw = Chip.Output("Yaw", PortType.Number)

local BEAT, USUAL_SPEED, SIZE = 0.05, 90, 0.5

-- A hologram is a model without a body. Its place is one in the world, so count from the chip.
local above = Entities.Self().Position + Vector3(0, 0, 70)
-- The fourth value is the scale: half the model's size along each of its axes.
local cube, why = Hologram.Create("models/dev/box.vmdl", above, Angles.Zero, Vector3(SIZE, SIZE, SIZE))
-- Refused, the call gives nil and why: Failure.NotAllowed, Failure.TooMany, Failure.NoModel, Failure.BadValue.
if not cube then print("no hologram:", why) return end

local yaw = 0

-- Chip.Every hands over the seconds that really passed: moving by them keeps the pace
-- even when a beat comes late.
Chip.Every(BEAT, function(dt)
	local speed = if Speed.Value ~= 0 then Speed.Value else USUAL_SPEED
	yaw = (yaw + speed * dt) % 360
	cube:SetAngles(Angles(0, yaw, 0))
	cube:SetColor(Color.FromHsv(yaw, 1, 1))
	Yaw.Value = math.round(yaw)
end)
```

Try it: place the chip. Wire a number into Speed for another pace, in degrees a second. A negative number turns the cube the other way.

## Level meter

Draws a number from 0 to 100 as a figure and a bar on a Chip Screen.

```lua
--@name Level meter

local Screen = Chip.Input("Screen", PortType.Screen)
local Level = Chip.Input("Level", PortType.Number)

local W = Render.Width
local X, Y, BAR_W, BAR_H = 56, 200, 400, 48

-- Draw calls only collect shapes. Render.Frame() makes the picture of them, Show sends it.
local function show()
	-- Value is the screen, or nil while nothing is wired.
	local screen = Screen.Value
	if not screen then return end

	local level = math.clamp(Level.Value, 0, 100)
	Render.Clear(Color.FromBytes(12, 18, 32))
	Render.SetColor(Color.White)
	Render.SetTextAlign(TextAlign.Center)
	Render.DrawText(W / 2, 110, `{math.round(level)} %`, 36)
	Render.SetColor(Color.FromBytes(60, 70, 96))
	Render.DrawRect(X, Y, BAR_W, BAR_H)
	-- A colour from its place on the colour wheel: 0 is red, 120 green.
	Render.SetColor(Color.FromHsv(level * 1.2, 0.8, 1))
	Render.DrawRect(X, Y, BAR_W * level / 100, BAR_H)

	local ok, why = screen:Show(Render.Frame())
	if not ok then print("not shown:", why) end
end

-- A picture stays on the screen: draw again only when what it shows has changed.
Screen.Changed:Connect(show)
Level.Changed:Connect(show)
show()
```

Try it: place a Chip Screen and wire its Link output into Screen. Wire a Dial into Level and turn it.

![Chip Screens showing drawings made by chips](../../images/screens.jpg)

## Lamp driver

Switches a Lamp on while Value is above 50, without a wire into the lamp's On.

```lua
--@name Lamp driver

local Lamp = Chip.Input("Lamp", PortType.Link)
local Value = Chip.Input("Value", PortType.Number)
local Status = Chip.Output("Status", PortType.String)

local LIMIT = 50

local function drive()
	-- Value is the part, or nil while nothing is wired.
	local lamp = Lamp.Value
	if not lamp then
		Status.Value = "wire a Lamp's Link into Lamp"
		return
	end

	-- SetInput drives an input by its name, without a wire. It is refused for a part that
	-- has no such input and for an input a wire feeds: the wire wins.
	local on = Value.Value > LIMIT
	local ok, why = lamp:SetInput("On", on)
	if ok then
		Status.Value = lamp.Name .. (if on then " is on" else " is off")
	else
		-- The reason is a member of the enum Failure; its Name is its text.
		Status.Value = `{lamp.Name} refused: {why.Name}`
	end
end

Lamp.Changed:Connect(drive)
Value.Changed:Connect(drive)
drive()
```

Try it: place a Lamp and wire its Link output into Lamp. Wire a Dial into Value and turn it past 50.

## Blast meter

Counts explosions and tells how far away the last one was and who set it off.

```lua
--@name Blast meter

local Out = Chip.Outputs {
	Blasts = PortType.Number, Distance = PortType.Number,
	InReach = PortType.Boolean, By = PortType.String, Bang = PortType.Trigger,
}

local me = Entities.Self()
local blasts = 0

-- The handler runs in the chip's next tick, once for each explosion.
Entities.Exploded:Connect(function(explosion)
	blasts += 1
	local distance = explosion.Position:Distance(me.Position)
	Out.Blasts.Value, Out.Distance.Value = blasts, math.round(distance)
	Out.InReach.Value = distance <= explosion.Radius

	-- Attacker is nil when nobody is credited, or when the chip may not see them.
	local by = explosion.Attacker
	Out.By.Value = by and by.Name or "nobody"
	Out.Bang:Pulse()
end)

-- With Entities switched off for chips the event never fires.
if not Chip.Allows(Library.Entities) then print("Entities is switched off for chips here") end
```

Try it: wire Distance into a Display and Bang into anything that takes a trigger, then set off dynamite or a FluxWire Explosive. InReach is true when the chip stood inside the blast.

## Car dashboard

Finds a vehicle of yours and shows its speed, gear and driver.

```lua
--@name Car dashboard

local Out = Chip.Outputs {
	Speed = PortType.Number, Gear = PortType.Number,
	Driver = PortType.String, Text = PortType.String,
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
		Out.Speed.Value, Out.Gear.Value, Out.Driver.Value = speed, car.Gear, driver and driver.Name or ""
		Out.Text.Value = table.concat({ car.Name, `{speed} u/s in gear {car.Gear}`, `{who} drives` }, "\n")
		task.wait(EVERY)
	else
		task.wait(SEARCH)
	end
end
```

Try it: spawn a car, place the chip anywhere and wire Text into a Text Screen. Then drive: Speed is in units a second, negative backwards.

## Chat door

The chip's owner writes "!open" in the chat, and Door is true for five seconds.

```lua
--@name Chat door

local Door = Chip.Output("Door", PortType.Boolean)

local OPEN_SECONDS = 5
local closing

-- Chat.Tell writes to the chip's owner alone. It is refused when lines come too fast.
local function tell(text)
	local ok, why = Chat.Tell(text)
	if not ok then print("not told:", why) end
end

Chat.Said:Connect(function(player, text)
	-- Everyone's lines arrive here. Without an owner to compare with, nil would equal a
	-- nil player, so that is asked first.
	local owner = Players.Owner()
	if not owner or player ~= owner then return end
	if text:lower():trim() ~= "!open" then return end

	-- A second "!open" while the door is open starts its time anew.
	if closing then task.cancel(closing) end
	Door.Value = true
	tell(`door open for {OPEN_SECONDS} s`)
	closing = task.delay(OPEN_SECONDS, function()
		Door.Value = false
		closing = nil
	end)
end)

if not Chip.Allows(Library.Chat) then print("Chat is switched off for chips here") end
```

Try it: wire Door into a Lamp and write `!open` in the chat. The lamp is on for five seconds, and the chip answers in your chat.

## See also

- [The Chip](README.md): ports, events, tasks, the world and the limits.
- [The language](language.md): what the chip's Lua has and what it lacks.
- [Reference](reference/README.md): every library, function, event and enum.
- The `examples` folder in the chip editor's file list holds many more scripts, in steps that build on each other.
