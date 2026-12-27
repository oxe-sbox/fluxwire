# Examples: grid

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/grid`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Grid 1: Ticker

```lua
--@name Grid 1: Ticker
-- Step 1 of 3 in examples/grid. Shows: a Grid, a board of characters that reaches a Text
-- Screen over a single string wire.
-- Try it: wire Screen into a Text Screen's Text. A message runs through the middle of a frame.
-- Next: 2_scoreboard writes single cells and columns, and only when something changed.
local Screen = Chip.Output("Screen", PortType.String)

local WIDTH, HEIGHT = 20, 3
local MESSAGE = "FLUXWIRE CHIP  *  "
local STEP = 0.2

-- So many columns and rows, and the character every cell starts as.
local board = Grid.Create(WIDTH, HEIGHT, " ")
-- A whole row at once; rows count from 1 at the top.
board:SetRow(1, string.rep("=", WIDTH))
board:SetRow(HEIGHT, string.rep("=", WIDTH))

-- The message several times over, so that a window of the grid's width fits wherever it starts.
local tape, start = string.rep(MESSAGE, 2 + WIDTH // #MESSAGE), 1
while true do
	board:SetRow(2, tape:sub(start, start + WIDTH - 1))
	-- Text is the whole grid, a line for each row: one assignment sends the picture.
	Screen.Value = board.Text
	start = start % #MESSAGE + 1
	task.wait(STEP)
end
```

## Grid 2: Scoreboard

```lua
--@name Grid 2: Scoreboard
-- Step 2 of 3 in examples/grid. Shows: a table with columns, written cell by cell with Set,
-- and drawn only when one of its values changed.
-- Try it: wire Screen into a Text Screen's Text and numbers from 0 to 100 into Fuel, Heat and
-- Load. Each gets a row with its name, a bar and the number; a > marks the highest.
-- Next: 3_snake moves things across a grid frame by frame: a whole game on one wire.
local In = Chip.Inputs { Fuel = PortType.Number, Heat = PortType.Number, Load = PortType.Number }
local Screen = Chip.Output("Screen", PortType.String)

local ROWS = { In.Fuel, In.Heat, In.Load }
local FULL = 100
-- The column each part of a row starts in, and how long a full bar is.
local MARK_X, NAME_X, BAR_X, VALUE_X, BAR = 1, 3, 9, 21, 10
local WIDTH, HEAD = 24, 2

local board = Grid.Create(WIDTH, HEAD + #ROWS, " ")

local function draw()
	-- Back to blanks: without a character, Fill takes the one the grid was made with.
	board:Fill()
	board:Set(NAME_X, 1, "NAME")
	board:Set(BAR_X, 1, "LEVEL")
	board:Set(VALUE_X, 1, "  %")
	board:SetRow(HEAD, string.rep("-", board.Width))

	local highest = 1
	for i, port in ipairs(ROWS) do
		if port.Value > ROWS[highest].Value then highest = i end
	end

	for i, port in ipairs(ROWS) do
		local y = HEAD + i
		local filled = math.round(math.clamp(port.Value / FULL, 0, 1) * BAR)
		-- Set writes from a column to the right and leaves the rest of the row as it is, so
		-- every column is written on its own and none has to know how wide the others are.
		board:Set(NAME_X, y, port.Name)
		board:Set(BAR_X, y, string.rep("#", filled) .. string.rep(".", BAR - filled))
		-- %3d puts the number at the right edge of three characters.
		board:Set(VALUE_X, y, string.format("%3d", math.round(port.Value)))
	end
	board:Set(MARK_X, HEAD + highest, ">")

	Screen.Value = board.Text
end

-- No loop here: the picture only changes when an input does, and in between the chip rests.
for _, port in ipairs(ROWS) do
	port.Changed:Connect(draw)
end
draw()
```

## Grid 3: Snake

```lua
--@name Grid 3: Snake
-- Step 3 of 3 in examples/grid. Shows: a whole game on a grid of characters, 16 by 12 cells, with
-- one text wire as its picture.
-- Try it: wire Screen into a Text Screen's Text: that one wire is the whole picture, the status
-- line above the board. Wire a Pod Controller's W, A, S, D, Space and Active into the inputs of
-- the same names and sit down in a seat of its contraption: W A S D steer, Space starts again,
-- and the game only runs while someone sits there.
-- More whole games: examples/projects.
local Up, Left, Down, Right = Chip.Input("W", PortType.Boolean), Chip.Input("A", PortType.Boolean), Chip.Input("S", PortType.Boolean), Chip.Input("D", PortType.Boolean)
local Restart, Active, Seed = Chip.Input("Space", PortType.Boolean), Chip.Input("Active", PortType.Boolean), Chip.Input("Seed", PortType.Number)
local Screen, Score = Chip.Output("Screen", PortType.String), Chip.Output("Score", PortType.Number)
-- Where the head and the food are, in cells: for a sound, a light or an autopilot.
local Head, Food = Chip.Output("Head", PortType.Vector3), Chip.Output("Food", PortType.Vector3)

local WIDTH, HEIGHT, STEP = 16, 12, 0.15
-- Cells are ■ and ◻: the screen's font draws them equally wide (34.5 px each at size 20, measured
-- in the editor), while □ and ● are narrower and shifted the rows against each other.
local BODY, EMPTY, FOOD = "■", "◻", "○"
local board = Grid.Create(WIDTH, HEIGHT, EMPTY)

local random = 1
local function roll(n)
	random = (random * 75 + 74) % 65537
	return random % n + 1
end

local body, dx, dy, wantX, wantY, food, score, alive

local function placeFood()
	-- Random tries first; on a crowded board the first free cell.
	for _ = 1, 64 do
		local x, y = roll(WIDTH), roll(HEIGHT)
		if board:Get(x, y) == EMPTY then
			food = { x, y }
			board:Set(x, y, FOOD)
			Food.Value = Vector3(x, y, 0)
			return
		end
	end
	for y = 1, HEIGHT do
		for x = 1, WIDTH do
			if board:Get(x, y) == EMPTY then
				food = { x, y }
				board:Set(x, y, FOOD)
				Food.Value = Vector3(x, y, 0)
				return
			end
		end
	end
	food = nil
end

local function status()
	if not alive then return `GAME OVER  {score}  ·  SPACE` end
	return Active.Value and `SNAKE  {score}` or "SIT DOWN TO PLAY"
end

local function draw()
	Screen.Value = status() .. "\n" .. board.Text
end

local function reset()
	random = math.floor(Seed.Value) % 65537 + 1
	board:Fill()
	body = {}
	for i = 1, 3 do
		body[i] = { 6 - i, 6 }
		board:Set(6 - i, 6, BODY)
	end
	dx, dy, wantX, wantY = 1, 0, 1, 0
	score, alive = 0, true
	Head.Value = Vector3(5, 6, 0)
	Score.Value = 0
	placeFood()
	draw()
	print("start")
end

local function step()
	-- A turn back into the neck is ignored, as in every snake.
	if wantX ~= -dx or wantY ~= -dy then dx, dy = wantX, wantY end
	local head = body[1]
	local x, y = head[1] + dx, head[2] + dy
	local ate = food ~= nil and x == food[1] and y == food[2]
	if not ate then
		local tail = table.remove(body)
		board:Set(tail[1], tail[2], EMPTY)
	end
	-- A cell outside the grid reads nil: the wall needs no check of its own.
	if board:Get(x, y) ~= EMPTY and not ate then
		alive = false
		print("dead", score)
		return
	end
	table.insert(body, 1, { x, y })
	board:Set(x, y, BODY)
	Head.Value = Vector3(x, y, 0)
	if ate then
		score += 1
		Score.Value = score
		print("eat", score)
		placeFood()
	end
end

local function steer(x, y)
	return function(down)
		if down then wantX, wantY = x, y end
	end
end
Up.Changed:Connect(steer(0, -1))
Down.Changed:Connect(steer(0, 1))
Left.Changed:Connect(steer(-1, 0))
Right.Changed:Connect(steer(1, 0))
Restart.Changed:Connect(function(down)
	if down and not alive then reset() end
end)
Active.Changed:Connect(function() draw() end)

reset()
while true do
	if alive and Active.Value then
		step()
		draw()
	end
	task.wait(STEP)
end
```
