# Examples: live

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/live`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Live 1: Glide

```lua
--@name Live 1: Glide
-- Step 1 of 3 in examples/live. Shows: a picture that is sent once and then moves by itself.
-- Try it: wire a Chip Screen's Link into Screen; the ball runs back and forth while the chip rests.
-- Next: 2_orbit adds Sin, Cos and Map on one live value, and a live text.
local Screen = Chip.Input("Screen", PortType.Screen)

local LEFT, RIGHT, SECONDS = 40, 472, 2

-- A live value stands in a draw call where a number goes; the picture follows it from then on.
local x = Render.Live(LEFT)

local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(12, 18, 32))
	Render.SetColor(Color.FromBytes(80, 96, 130))
	Render.DrawLine(LEFT, 220, RIGHT, 220, 2)
	Render.SetColor(Color.Orange)
	Render.DrawCircle(x, 192, 24)
	Screen.Value:Show(Render.Frame())
end
Screen.Changed:Connect(show)
show()

-- Glide tells every screen where to go and how long it takes: no picture and no tick in between.
local to = RIGHT
while true do
	x:Glide(to, SECONDS)
	task.wait(SECONDS)
	to = to == RIGHT and LEFT or RIGHT
end
```

## Live 2: Orbit

```lua
--@name Live 2: Orbit
-- Step 2 of 3 in examples/live. Shows: one live value in many places of a picture, through Sin, Cos
-- and Map, and a live text.
-- Try it: wire a Chip Screen's Link into Screen; a planet circles, a hand and a bar follow the same
-- angle, and the text counts the laps. Laps counts them on a wire.
-- Next: 3_gauges adds inputs that drive live values.
local Screen = Chip.Input("Screen", PortType.Screen)
local Laps = Chip.Output("Laps", PortType.Number)

local CX, CY, ORBIT, LAP = 256, 170, 110, 6
local TURN = math.pi * 2

-- A live value is a number or a text; both are changed without sending the picture again.
local angle, label = Render.Live(0), Render.Live("lap 0")

local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(8, 10, 22))
	Render.SetColor(Color.FromBytes(60, 70, 100))
	Render.DrawCircleOutline(CX, CY, ORBIT, 1)
	Render.SetColor(Color.Yellow)
	Render.DrawCircle(CX, CY, 26)
	-- Cos and Sin of the angle, times the radius, plus the centre: a point on the circle.
	Render.SetColor(Color.FromBytes(90, 170, 255))
	Render.DrawCircle(angle:Cos(ORBIT, CX), angle:Sin(ORBIT, CY), 12)
	Render.SetColor(Color.FromBytes(255, 255, 255, 120))
	Render.DrawLine(CX, CY, angle:Cos(60, CX), angle:Sin(60, CY), 2)
	-- Map is the value times a scale plus an offset: here the width of a bar, full after one lap.
	Render.SetColor(Color.Orange)
	Render.DrawRect(56, 330, angle:Map(400 / TURN), 10)
	Render.SetColor(Color.White)
	Render.DrawText(56, 344, label, 18)
	Screen.Value:Show(Render.Frame())
end
Screen.Changed:Connect(show)
show()

local laps = 0
while true do
	-- From 0 again each lap: the third value is where the glide starts.
	angle:Glide(TURN, LAP, 0)
	task.wait(LAP)
	laps += 1
	Laps.Value = laps
	label.Value = `lap {laps}`
end
```

## Live 3: Gauges

```lua
--@name Live 3: Gauges
-- Step 3 of 3 in examples/live. Shows: inputs that drive live values, so a changed number costs a few
-- bytes on the network and never a new picture.
-- Try it: wire a Chip Screen's Link into Screen and numbers into Speed (0 to 200), Fuel and Heat (0 to
-- 1). The needle, the bars and the texts follow smoothly. Pictures stays at 1 however often the
-- inputs change, Bytes is what that one picture weighed, and Warning is on while Fuel is low or
-- Heat is high.
local Screen = Chip.Input("Screen", PortType.Screen)
local In = Chip.Inputs { Speed = PortType.Number, Fuel = PortType.Number, Heat = PortType.Number }
local Out = Chip.Outputs { Pictures = PortType.Number, Bytes = PortType.Number, Warning = PortType.Boolean }

local MAX_SPEED, LOW_FUEL, HOT = 200, 0.15, 0.85
-- How long a value takes to reach a new reading: long enough to look like a needle.
local SETTLE = 0.4
local CX, CY, RADIUS = 170, 200, 120
-- The dial runs from the lower left over the top to the lower right, in degrees and in radians.
local START, SWEEP = 135, 270
local START_RAD, SWEEP_RAD = math.rad(START), math.rad(SWEEP)
local BAR_X, BAR_Y, BAR_W, BAR_H = 360, 90, 44, 200

-- The needle's angle in radians, the bars' fill from 0 to 1, and three texts.
local needle = Render.Live(START_RAD)
local fuel, heat = Render.Live(0), Render.Live(0)
local speedText, fuelText, heatText = Render.Live("0"), Render.Live("0 %"), Render.Live("0 %")
local warning = Render.Live("")

local pictures = 0

local function dial()
	Render.SetColor(Color.FromBytes(40, 48, 70))
	Render.DrawArc(CX, CY, RADIUS, START, SWEEP, 16)
	Render.SetColor(Color.FromBytes(200, 60, 60))
	Render.DrawArc(CX, CY, RADIUS, START + SWEEP * 0.8, SWEEP * 0.2, 16)
	Render.SetColor(Color.White)
	for i = 0, 4 do
		local a = START_RAD + SWEEP_RAD * i / 4
		local x, y = math.cos(a), math.sin(a)
		local from, to = RADIUS - 24, RADIUS - 10
		Render.DrawLine(CX + x * from, CY + y * from, CX + x * to, CY + y * to, 3)
	end
	-- The only moving part of the dial: its end follows the live angle.
	Render.SetColor(Color.Orange)
	Render.DrawLine(CX, CY, needle:Cos(RADIUS - 30, CX), needle:Sin(RADIUS - 30, CY), 5)
	Render.DrawCircle(CX, CY, 10)
	Render.SetColor(Color.White)
	Render.SetFont(Font.Mono)
	Render.SetTextAlign(TextAlign.Center)
	Render.DrawText(CX, CY + 50, speedText, 34)
end

-- A bar that grows upwards: its top edge and its height follow the same value.
local function bar(x, live, text, title, color)
	Render.SetColor(Color.FromBytes(40, 48, 70))
	Render.DrawRect(x, BAR_Y, BAR_W, BAR_H)
	Render.SetColor(color)
	Render.DrawRect(x, live:Map(-BAR_H, BAR_Y + BAR_H), BAR_W, live:Map(BAR_H))
	Render.SetColor(Color.White)
	Render.DrawText(x + BAR_W / 2, BAR_Y + BAR_H + 10, text, 16)
	Render.DrawText(x + BAR_W / 2, BAR_Y - 26, title, 16)
end

local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(12, 18, 32))
	dial()
	bar(BAR_X, fuel, fuelText, "FUEL", Color.FromBytes(60, 200, 110))
	bar(BAR_X + 70, heat, heatText, "HEAT", Color.FromBytes(255, 120, 60))
	Render.SetColor(Color.FromBytes(255, 80, 80))
	Render.DrawText(256, 344, warning, 20)
	local picture = Render.Frame()
	local ok, why = Screen.Value:Show(picture)
	if not ok then print("not shown:", why) return end
	pictures += 1
	Out.Pictures.Value = pictures
	Out.Bytes.Value = picture.Bytes
end

local function warn()
	local low, hot = In.Fuel.Value < LOW_FUEL, In.Heat.Value > HOT
	Out.Warning.Value = low or hot
	local text = if low and hot then "LOW FUEL  ·  HOT" elseif low then "LOW FUEL" elseif hot then "HOT" else ""
	-- An unchanged text is not sent again, but asking first saves the steps too.
	if text ~= warning.Value then warning.Value = text end
end

-- A reading changes live values only: the picture on the screens is the one sent at the start.
In.Speed.Changed:Connect(function(speed)
	local share = math.clamp(speed / MAX_SPEED, 0, 1)
	needle:Glide(START_RAD + SWEEP_RAD * share, SETTLE)
	speedText.Value = tostring(math.round(speed))
end)

In.Fuel.Changed:Connect(function(value)
	fuel:Glide(math.clamp(value, 0, 1), SETTLE)
	fuelText.Value = `{math.round(math.clamp(value, 0, 1) * 100)} %`
	warn()
end)

In.Heat.Changed:Connect(function(value)
	heat:Glide(math.clamp(value, 0, 1), SETTLE)
	heatText.Value = `{math.round(math.clamp(value, 0, 1) * 100)} %`
	warn()
end)

-- A screen wired in later gets the picture then; it is the only reason to send one again.
Screen.Changed:Connect(show)
warn()
show()
```
