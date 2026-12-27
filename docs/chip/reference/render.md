# Render

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Draws a picture for a Chip Screen: draw, then Render.Frame() gives the picture and screen:Show( picture ) puts it on a screen. 512 × 384 units; +x right, +y down; a colour is a Color.

### `Render.Clear([color: Color])`

Starts the picture with a colour, black by default.

```lua
local Screen = Chip.Input("Screen", PortType.Screen)
local function show()
	Render.Clear(Color.FromBytes(12, 18, 32))
	if Screen.Value then Screen.Value:Show(Render.Frame()) end
end
Screen.Changed:Connect(show)
show()
```

### `Render.DrawArc(x, y, radius, start, sweep, [thickness])`

A piece of a circle's edge, for a gauge or a ring: from start, sweep degrees on. 0 points to the right and the degrees grow clockwise; one unit thick by default.

### `Render.DrawCircle(x, y, radius)`

A filled circle.

### `Render.DrawCircleOutline(x, y, radius, [thickness])`

The edge of a circle, one unit thick by default.

### `Render.DrawEllipse(x, y, radiusX, radiusY)`

A filled ellipse around x, y: radiusX wide to each side, radiusY high.

### `Render.DrawEllipseOutline(x, y, radiusX, radiusY, [thickness])`

The edge of an ellipse, one unit thick by default.

### `Render.DrawLine(x1, y1, x2, y2, [width])`

A line, one unit wide by default.

### `Render.DrawPie(x, y, radius, start, sweep)`

A filled slice of a circle, from start, sweep degrees on; angles as in DrawArc.

### `Render.DrawPolygon(points: table)`

A filled shape through its corners, x and y in turn: { x1, y1, x2, y2, x3, y3 }. Three to 32 corners, plain numbers.

### `Render.DrawPolyline(points: table, [width])`

A line through its points, x and y in turn, as a graph's curve; one unit wide by default. Two to 32 points, plain numbers.

### `Render.DrawRect(x, y, w, h)`

A filled rectangle.

```lua
local Screen = Chip.Input("Screen", PortType.Screen)
local Level = Chip.Input("Level", PortType.Number)
local function show()
	Render.Clear(Color.Black)
	Render.SetColor(Color.Green)
	Render.DrawRect(20, 20, math.clamp(Level.Value, 0, 1) * (Render.Width - 40), 60)
	if Screen.Value then Screen.Value:Show(Render.Frame()) end
end
Screen.Changed:Connect(show)
Level.Changed:Connect(show)
show()
```

### `Render.DrawRectOutline(x, y, w, h, [thickness])`

The edge of a rectangle, one unit thick by default.

### `Render.DrawRoundedRect(x, y, w, h, radius)`

A filled rectangle with round corners.

### `Render.DrawRoundedRectOutline(x, y, w, h, radius, [thickness])`

The edge of a rectangle with round corners, one unit thick by default.

### `Render.DrawText(x, y, text, [size])`

Text from its top left corner, 16 units high by default; a live value as the text shows what it holds. At most 32 texts a picture.

```lua
local Screen = Chip.Input("Screen", PortType.Screen)
local Text = Chip.Input("Text", PortType.String)
local function show()
	Render.Clear(Color.Black)
	Render.SetColor(Color.White)
	Render.DrawText(20, 20, Text.Value, 32)
	if Screen.Value then Screen.Value:Show(Render.Frame()) end
end
Screen.Changed:Connect(show)
Text.Changed:Connect(show)
show()
```

### `Render.DrawTriangle(x1, y1, x2, y2, x3, y3)`

A filled triangle.

### `Render.Frame()`

Gives: `Picture`

The picture drawn since the last Frame, and starts the next. Show it on a Chip Screen: screen:Show( Render.Frame() ).

```lua
local Screen = Chip.Input("Screen", PortType.Screen)
Render.Clear(Color.Blue)
local picture = Render.Frame()
Screen.Changed:Connect(function(screen)
	if screen then screen:Show(picture) end
end)
```

### `Render.Height`

Gives: `number`

The screen's height in units: 384.

### `Render.Live([start])`

Gives: `Live`

A live value: a number or a text a picture follows. Hand it to a draw call where a number or a text goes; changing it afterwards moves the picture on every player's screen without sending the picture again. At most 32 a chip.

### `Render.SetColor(color: Color)`

The colour of what is drawn next: Color.Red, Color.FromBytes( 255, 128, 0 ), or one kept in a local. Its a is how opaque.

```lua
local Screen = Chip.Input("Screen", PortType.Screen)
local function show()
	Render.Clear(Color.Black)
	Render.SetColor(Color.Red)
	Render.DrawRect(40, 40, 120, 80)
	Render.SetColor(Color.Yellow)
	Render.DrawRect(200, 40, 120, 80)
	if Screen.Value then Screen.Value:Show(Render.Frame()) end
end
Screen.Changed:Connect(show)
show()
```

### `Render.SetDash([on, off])`

Edges and lines drawn next are dashed: on units drawn, off left out. Without numbers they are whole again.

### `Render.SetFont(font: Font)`

The font of the texts drawn next: Font.Title, Font.Body or Font.Mono.

### `Render.SetGradient(x1, y1, x2, y2, color: Color)`

What is filled next runs from the colour of SetColor at x1, y1 to this colour at x2, y2. The next SetColor ends it. Edges, lines and text keep the one colour.

### `Render.SetTextAlign(align: TextAlign)`

Where the texts drawn next lie to their x: from it, around it or up to it.

### `Render.Width`

Gives: `number`

The screen's width in units: 512.
