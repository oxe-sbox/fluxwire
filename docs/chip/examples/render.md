# Examples: render

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/render`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Render 1: Hello screen

```lua
--@name Render 1: Hello screen
-- Step 1 of 3 in examples/render. Shows: the smallest picture on a Chip Screen.
-- Try it: wire a Chip Screen's Link into Screen; a text wired into Text replaces the greeting.
-- Next: 2_dashboard adds round corners, gradients, arcs, fonts and a picture that moves.
local Screen = Chip.Input("Screen", PortType.Screen)
local Text = Chip.Input("Text", PortType.String)

local W = Render.Width

-- Draw calls only collect shapes. Render.Frame() makes the picture of them, Show sends it.
local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(12, 18, 32))
	Render.SetColor(Color.FromBytes(57, 208, 196))
	Render.DrawCircle(W / 2, 120, 48)
	Render.SetColor(Color.White)
	Render.SetTextAlign(TextAlign.Center)
	Render.DrawText(W / 2, 200, Text.Value ~= "" and Text.Value or "Hello, screen", 32)
	local ok, why = Screen.Value:Show(Render.Frame())
	if not ok then print("not shown:", why) end
end

-- A picture stays on the screen: draw again only when what it shows has changed.
Screen.Changed:Connect(show)
Text.Changed:Connect(show)
show()
```

## Render 2: Dashboard

```lua
--@name Render 2: Dashboard
-- Step 2 of 3 in examples/render. Shows: what Render draws beyond rectangles and circles: round
-- corners, a fill that runs from one colour to another, an arc as a gauge, a pie with a hole, a
-- polygon, a dashed line, a curve through its points, and text in a font and to a side.
-- Try it: wire a Chip Screen's Link into Screen; a gauge, a ring and a graph follow one value
-- that swings up and down.
-- Next: 3_scene draws a whole moving picture, frame by frame.
local Screen = Chip.Input("Screen", PortType.Screen)

local W = Render.Width
local FRAME = 0.1
local POINTS = 16

local t = 0
local history = {}

local function panel(x, y, w, h)
	Render.SetColor(Color.FromBytes(34, 42, 62))
	Render.SetGradient(x, y, x, y + h, Color.FromBytes(16, 18, 28))
	Render.DrawRoundedRect(x, y, w, h, 14)
	Render.SetColor(Color.FromBytes(80, 96, 130))
	Render.DrawRoundedRectOutline(x, y, w, h, 14, 2)
end

local function heading()
	Render.SetColor(Color.FromBytes(255, 200, 80))
	Render.DrawPolygon({ 22, 14, 40, 26, 22, 38, 28, 26 })
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.SetFont(Font.Title)
	Render.SetTextAlign(TextAlign.Left)
	Render.DrawText(50, 12, "Dashboard", 24)
	local seconds = math.floor(t)
	Render.SetColor(Color.FromBytes(255, 255, 255, 160))
	Render.SetFont(Font.Mono)
	Render.SetTextAlign(TextAlign.Right)
	Render.DrawText(W - 20, 18, `{seconds} s`, 14)
end

-- Angles are degrees, 0 to the right, growing clockwise: the gauge opens downwards.
local function gauge(value)
	local cx, cy, r = 130, 150, 78
	panel(20, 50, 220, 200)
	Render.SetColor(Color.FromBytes(60, 70, 96))
	Render.DrawArc(cx, cy, r, 135, 270, 14)
	Render.SetColor(Color.FromBytes(90, 220, 160))
	Render.DrawArc(cx, cy, r, 135, 270 * value, 14)
	local percent = math.floor(value * 100)
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.SetFont(Font.Mono)
	Render.SetTextAlign(TextAlign.Center)
	Render.DrawText(cx, cy - 20, `{percent} %`, 30)
	Render.SetFont(Font.Body)
	Render.DrawText(cx, cy + 46, "load", 16)
end

local function shares(value)
	local cx, cy, r = 379, 150, 72
	panel(266, 50, 226, 200)
	local used = 360 * (0.2 + 0.5 * value)
	Render.SetColor(Color.FromBytes(255, 170, 70))
	Render.DrawPie(cx, cy, r, -90, used)
	Render.SetColor(Color.FromBytes(90, 150, 255))
	Render.DrawPie(cx, cy, r, -90 + used, 360 - used)
	Render.SetColor(Color.FromBytes(22, 26, 40))
	Render.DrawEllipse(cx, cy, 34, 34)
	Render.SetColor(Color.FromBytes(255, 255, 255, 120))
	Render.DrawEllipseOutline(cx, cy, r + 6, r + 6, 1)
end

-- Made once and written over in every picture: a table made anew each time counts against
-- the chip's memory for good, and a picture every tick would fill it within a minute.
local curve, area = {}, {}

local function graph(value)
	local x0, y0, w, h = 36, 358, 440, 72
	panel(20, 266, 472, 104)
	table.insert(history, value)
	if #history > POINTS then
		table.remove(history, 1)
	end
	Render.SetColor(Color.FromBytes(255, 255, 255, 90))
	Render.SetDash(6, 6)
	Render.DrawLine(x0, y0 - h / 2, x0 + w, y0 - h / 2, 1)
	Render.SetDash()
	if #history < 2 then
		return
	end
	for i, v in ipairs(history) do
		local x, y = x0 + (i - 1) * w / (POINTS - 1), y0 - v * h
		curve[2 * i - 1] = x
		curve[2 * i] = y
		area[2 * i - 1] = x
		area[2 * i] = y
	end
	-- The area is the curve closed along the bottom; its last two corners follow the points.
	local last = 2 * #history
	area[last + 1] = x0 + (#history - 1) * w / (POINTS - 1)
	area[last + 2] = y0
	area[last + 3] = x0
	area[last + 4] = y0
	Render.SetColor(Color.FromBytes(120, 200, 255, 110))
	Render.SetGradient(x0, y0 - h, x0, y0, Color.FromBytes(120, 200, 255, 0))
	Render.DrawPolygon(area)
	Render.SetColor(Color.FromBytes(120, 200, 255))
	Render.DrawPolyline(curve, 3)
end

while true do
	local value = 0.5 + 0.45 * math.sin(t * 0.8)
	Render.Clear(Color.FromBytes(10, 12, 20))
	heading()
	gauge(value)
	shares(value)
	graph(value)
	local picture = Render.Frame()
	if Screen.Value then Screen.Value:Show(picture) end
	t += task.wait(FRAME)
end
```

## Render 3: Scene

```lua
--@name Render 3: Scene
-- Step 3 of 3 in examples/render. Shows: a whole picture drawn anew twenty times a second: a sky
-- in bands, a sun with a halo, mountains of triangles, a ball with its shadow, a clock and a bar
-- chart, all moving.
-- Try it: wire a Chip Screen's Link into Screen; Frames counts the pictures sent.
-- A picture that moves without being sent again: examples/live.
local Screen = Chip.Input("Screen", PortType.Screen)
local Frames = Chip.Output("Frames", PortType.Number)

local W, H = Render.Width, Render.Height
local FRAME = 0.05
local HORIZON = 250
local BANDS = 12

local t, frames = 0, 0

local function sky()
	for i = 0, BANDS - 1 do
		local f = i / (BANDS - 1)
		Render.SetColor(Color.FromBytes(20 + 210 * f, 40 + 120 * f, 110 + 80 * f))
		Render.DrawRect(0, i * HORIZON / BANDS, W, HORIZON / BANDS + 1)
	end
	local sx, sy = 452, 72 + math.sin(t * 0.3) * 10
	Render.SetColor(Color.FromBytes(255, 210, 120, 50))
	Render.DrawCircle(sx, sy, 46)
	Render.SetColor(Color.FromBytes(255, 230, 150))
	Render.DrawCircle(sx, sy, 28)
end

local function land()
	Render.SetColor(Color.FromBytes(60, 70, 110))
	Render.DrawTriangle(-40, HORIZON, 120, 120, 280, HORIZON)
	Render.DrawTriangle(180, HORIZON, 330, 140, 470, HORIZON)
	Render.SetColor(Color.FromBytes(235, 240, 255))
	Render.DrawTriangle(120, 120, 98, 148, 142, 148)
	Render.DrawTriangle(330, 140, 310, 166, 350, 166)
	Render.SetColor(Color.FromBytes(40, 120, 80))
	Render.DrawRect(0, HORIZON, W, H - HORIZON)
end

local function ball()
	local x = 60 + (t * 90) % (W - 120)
	local hop = math.abs(math.sin(t * 3))
	local y = HORIZON + 60 - hop * 90
	Render.SetColor(Color.FromBytes(0, 0, 0, 90))
	Render.DrawCircle(x, HORIZON + 72, 14 - hop * 6)
	Render.SetColor(Color.FromBytes(255, 90, 90))
	Render.DrawCircle(x, y, 14)
	Render.SetColor(Color.FromBytes(255, 255, 255, 160))
	Render.DrawCircle(x - 5, y - 5, 4)
end

local function clock()
	local cx, cy, r = 70, 70, 44
	Render.SetColor(Color.FromBytes(255, 255, 255, 40))
	Render.DrawCircle(cx, cy, r)
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.DrawCircleOutline(cx, cy, r, 3)
	for i = 0, 11 do
		local a = i * math.pi / 6
		Render.DrawLine(cx + math.sin(a) * (r - 8), cy - math.cos(a) * (r - 8), cx + math.sin(a) * (r - 3), cy - math.cos(a) * (r - 3), 2)
	end
	local minute, second = t / 60 * math.pi * 2, t * math.pi * 2 / 10
	Render.DrawLine(cx, cy, cx + math.sin(minute) * 26, cy - math.cos(minute) * 26, 4)
	Render.SetColor(Color.FromBytes(255, 90, 90))
	Render.DrawLine(cx, cy, cx + math.sin(second) * 36, cy - math.cos(second) * 36, 2)
end

local function chart()
	local x0, y0, bw = 300, 372, 22
	Render.SetColor(Color.FromBytes(0, 0, 0, 120))
	Render.DrawRect(x0 - 10, y0 - 98, 8 * (bw + 4) + 16, 104)
	for i = 0, 7 do
		local v = 0.55 + 0.45 * math.sin(t * 2 + i * 0.8)
		Render.SetColor(Color.FromBytes(60 + i * 24, 200 - i * 12, 255 - i * 20))
		Render.DrawRect(x0 + i * (bw + 4), y0 - v * 80, bw, v * 80)
	end
	Render.SetColor(Color.FromBytes(255, 255, 255, 200))
	Render.DrawRectOutline(x0 - 10, y0 - 98, 8 * (bw + 4) + 16, 104, 2)
end

local function labels()
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.DrawText(128, 20, "FluxWire Chip Screen", 26)
	Render.SetColor(Color.FromBytes(255, 255, 255, 180))
	Render.DrawText(300, 282, "load", 14)
	Render.DrawText(16, 352, `frame {frames}`, 14)
end

while true do
	Render.Clear(Color.FromBytes(10, 12, 20))
	sky()
	land()
	ball()
	clock()
	chart()
	labels()
	local picture = Render.Frame()
	if Screen.Value then Screen.Value:Show(picture) end
	frames += 1
	Frames.Value = frames
	t += task.wait(FRAME)
end
```
