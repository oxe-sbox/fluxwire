# Examples: projects

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/projects`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Flappy

```lua
--@name Flappy
-- Space flaps. Two pipes scroll by with a gap at a random height; each one passed scores.
-- A crash stops the bird, and the next Space starts again.
local Flap, Active, Seed = Chip.Input("Space", PortType.Boolean), Chip.Input("Active", PortType.Boolean), Chip.Input("Seed", PortType.Number)
local BirdY, Board, Status = Chip.Output("BirdY", PortType.Number), Chip.Output("Board", PortType.String), Chip.Output("Status", PortType.String)
-- Ports are written out, one by one: the game reads them from the text without running it.
local Pipes = Chip.Outputs { P1X = PortType.Number, P1T = PortType.Number, P1B = PortType.Number, P2X = PortType.Number, P2T = PortType.Number, P2B = PortType.Number }
local PipeX, PipeTop, PipeLow = {}, {}, {}
for i = 1, 2 do
	PipeX[i], PipeTop[i], PipeLow[i] = Pipes["P" .. i .. "X"], Pipes["P" .. i .. "T"], Pipes["P" .. i .. "B"]
end

-- The large screen's canvas: 512 by 384.
local FIELD_W, FIELD_H, FRAME = 512, 384, 0.05
local BIRD_X, BIRD = 120, 20
local GRAVITY, LIFT, SCROLL = 900, -280, 120
local PIPE_W, GAP, SPACING, MARGIN = 52, 110, 300, 32

local random = 1
local function roll(n)
	random = (random * 75 + 74) % 65537
	return random % n + 1
end

local y, speed, pipes, score, alive, started

local function gapTop() return MARGIN + roll(FIELD_H - GAP - MARGIN * 2) end

local function show()
	BirdY.Value = y
	for i = 1, 2 do
		PipeX[i].Value, PipeTop[i].Value, PipeLow[i].Value = pipes[i].x, pipes[i].top, pipes[i].top + GAP
	end
	Board.Value = tostring(score)
end

local function showStatus()
	if not alive then Status.Value = `CRASH  {score}  ·  SPACE` return end
	if not Active.Value then Status.Value = "SIT DOWN TO PLAY" return end
	Status.Value = started and "" or "SPACE TO FLAP"
end

local function reset()
	random = math.floor(Seed.Value) % 65537 + 1
	y, speed, score, alive, started = FIELD_H / 2 - BIRD / 2, 0, 0, true, false
	pipes = { { x = FIELD_W, top = gapTop(), passed = false }, { x = FIELD_W + SPACING, top = gapTop(), passed = false } }
	showStatus()
	show()
	print("start")
end

local function crash()
	alive = false
	showStatus()
	print("dead", score)
end

local function update(dt)
	speed += GRAVITY * dt
	y += speed * dt
	if y < 0 or y > FIELD_H - BIRD then
		y = math.clamp(y, 0, FIELD_H - BIRD)
		crash()
		return
	end
	for _, pipe in ipairs(pipes) do
		pipe.x -= SCROLL * dt
		if pipe.x < -PIPE_W then
			pipe.x += SPACING * 2
			pipe.top, pipe.passed = gapTop(), false
		end
		local overlaps = BIRD_X + BIRD > pipe.x and BIRD_X < pipe.x + PIPE_W
		if overlaps and (y < pipe.top or y + BIRD > pipe.top + GAP) then
			crash()
			return
		end
		if not pipe.passed and pipe.x + PIPE_W < BIRD_X then
			pipe.passed = true
			score += 1
			print("pass", score)
		end
	end
end

Flap.Changed:Connect(function(down)
	if not down or not Active.Value then return end
	if not alive then reset() return end
	started = true
	speed = LIFT
	showStatus()
end)
Active.Changed:Connect(function() showStatus() end)

reset()
while true do
	local dt = task.wait(FRAME)
	if alive and started and Active.Value then
		update(dt)
		show()
	end
end
```

## Music Player

```lua
--@name Music Player
-- A touchscreen jukebox: wire a screen's TouchX, TouchY and Touched in, its layout's Title, Info,
-- Progress, PlayColor, PlayLabel and Level out, and Pitch, Note and Volume to a sound emitter
-- (Note to its Play). The buttons are where the layout draws them.
local TouchX, TouchY, Touched = Chip.Input("TouchX", PortType.Number), Chip.Input("TouchY", PortType.Number), Chip.Input("Touched", PortType.Trigger)
local Title, Info, Progress = Chip.Output("Title", PortType.String), Chip.Output("Info", PortType.String), Chip.Output("Progress", PortType.Number)
local PlayColor, PlayLabel, Level = Chip.Output("PlayColor", PortType.Vector3), Chip.Output("PlayLabel", PortType.String), Chip.Output("Level", PortType.Number)
local Pitch, Note, Volume = Chip.Output("Pitch", PortType.Number), Chip.Output("Note", PortType.Trigger), Chip.Output("Volume", PortType.Number)

local FRAME, VOLUME_STEP = 0.05, 0.1
-- Public domain tunes as MIDI note and length in beats, one pair after another; 0 is a rest.
local SONGS = {
	{ name = "Ode to Joy", bpm = 150, notes = {
		64, 1, 64, 1, 65, 1, 67, 1, 67, 1, 65, 1, 64, 1, 62, 1, 60, 1, 60, 1, 62, 1, 64, 1, 64, 1.5, 62, 0.5, 62, 2,
		64, 1, 64, 1, 65, 1, 67, 1, 67, 1, 65, 1, 64, 1, 62, 1, 60, 1, 60, 1, 62, 1, 64, 1, 62, 1.5, 60, 0.5, 60, 2 } },
	{ name = "Twinkle Twinkle", bpm = 120, notes = {
		60, 1, 60, 1, 67, 1, 67, 1, 69, 1, 69, 1, 67, 2, 65, 1, 65, 1, 64, 1, 64, 1, 62, 1, 62, 1, 60, 2 } },
	{ name = "Frère Jacques", bpm = 132, notes = {
		60, 1, 62, 1, 64, 1, 60, 1, 60, 1, 62, 1, 64, 1, 60, 1, 64, 1, 65, 1, 67, 2, 0, 1, 64, 1, 65, 1, 67, 2 } },
}
-- The buttons of the layout this player comes with: x, y, width, height.
local BUTTONS = {
	previous = { 24, 150, 100, 70 },
	play = { 140, 150, 120, 70 },
	next = { 276, 150, 100, 70 },
	quieter = { 392, 150, 48, 70 },
	louder = { 448, 150, 48, 70 },
}
local PLAYING_COLOR, PAUSED_COLOR = Vector3(0.22, 0.82, 0.47), Vector3(0.3, 0.34, 0.4)

local track, playing, volume, played, noteIndex, untilNext, length

local function lengthOf(song)
	local beats = 0
	for i = 2, #song.notes, 2 do beats += song.notes[i] end
	return beats * 60 / song.bpm
end

local function clock(seconds)
	local whole = math.floor(seconds)
	return string.format("%d:%02d", whole // 60, whole % 60)
end

local function show()
	Title.Value = SONGS[track].name
	Info.Value = `{track} / {#SONGS}  ·  {clock(played)} / {clock(length)}`
	Progress.Value = length > 0 and math.min(played / length, 1) or 0
	PlayColor.Value = playing and PLAYING_COLOR or PAUSED_COLOR
	PlayLabel.Value = playing and "PAUSE" or "PLAY"
	Level.Value = volume
end

local function choose(index)
	track = (index - 1) % #SONGS + 1
	played, noteIndex, untilNext = 0, 1, 0
	length = lengthOf(SONGS[track])
	print("track", track)
	show()
end

local function inside(button, x, y)
	return x >= button[1] and x <= button[1] + button[3] and y >= button[2] and y <= button[2] + button[4]
end

local function setVolume(value)
	volume = math.clamp(math.round(value * 10) / 10, 0, 1)
	Volume.Value = volume
	print("volume", volume)
	show()
end

Touched.Changed:Connect(function()
	local x, y = TouchX.Value, TouchY.Value
	if inside(BUTTONS.play, x, y) then
		playing = not playing
		print(playing and "play" or "pause", track)
		show()
	elseif inside(BUTTONS.next, x, y) then
		choose(track + 1)
	elseif inside(BUTTONS.previous, x, y) then
		-- As on any player: back to the start first, to the song before only from its start.
		if played > 2 then choose(track) else choose(track - 1) end
	elseif inside(BUTTONS.quieter, x, y) then
		setVolume(volume - VOLUME_STEP)
	elseif inside(BUTTONS.louder, x, y) then
		setVolume(volume + VOLUME_STEP)
	end
end)

local function play(dt)
	local song = SONGS[track]
	played += dt
	untilNext -= dt
	if untilNext > 0 then return end
	if noteIndex > #song.notes then
		choose(track + 1)
		return
	end
	local midi, beats = song.notes[noteIndex], song.notes[noteIndex + 1]
	noteIndex += 2
	untilNext += beats * 60 / song.bpm
	if midi > 0 then
		-- Pitch 1 plays the sound as recorded; that is taken as C5 (MIDI 72).
		Pitch.Value = 2 ^ ((midi - 72) / 12)
		Note:Pulse()
		print("note", midi)
	end
end

playing, volume = false, 0.6
Volume.Value = volume
choose(1)
local sinceShown = 0
while true do
	local dt = task.wait(FRAME)
	if playing then
		play(dt)
		sinceShown += dt
		-- The clock and the bar change slowly: four times a second is enough for a screen.
		if sinceShown >= 0.25 then
			sinceShown = 0
			show()
		end
	end
end
```

## Pong

```lua
--@name Pong
-- You on the left with W and S, the chip on the right. First to 5; Space serves a new match.
-- The screen binds the paddles' Y, the ball's X and Y, the score and the status.
local In = Chip.Inputs { W = PortType.Boolean, S = PortType.Boolean, Space = PortType.Boolean, Active = PortType.Boolean }
local Out = Chip.Outputs { LY = PortType.Number, RY = PortType.Number, BX = PortType.Number, BY = PortType.Number, Board = PortType.String, Status = PortType.String }
-- Nobody in the seat: no key and no frame runs, only Active itself is still heard.
Chip.ActiveWhile(In.Active)

-- The large screen's canvas: 512 by 384.
local FIELD_W, FIELD_H, FRAME = 512, 384, 0.05
local PADDLE_H, PADDLE_W, BALL = 64, 12, 12
local LEFT_X, RIGHT_X = 24, 476
local PLAYER_SPEED, CPU_SPEED, BALL_SPEED, WIN = 340, 190, 260, 5

local left, right, bx, by, vx, vy, you, cpu, playing

local function show()
	Out.LY.Value, Out.RY.Value, Out.BX.Value, Out.BY.Value = left, right, bx, by
end

local function showStatus()
	if not playing then
		Out.Status.Value = you >= WIN and "YOU WIN  ·  SPACE" or "CPU WINS  ·  SPACE"
	else
		Out.Status.Value = In.Active.Value and "PONG" or "SIT DOWN TO PLAY"
	end
	Out.Board.Value = `{you} : {cpu}`
end

local function serve(toward)
	bx, by = FIELD_W / 2 - BALL / 2, FIELD_H / 2 - BALL / 2
	vx, vy = BALL_SPEED * toward, BALL_SPEED * 0.35
end

local function newMatch()
	left, right = (FIELD_H - PADDLE_H) / 2, (FIELD_H - PADDLE_H) / 2
	you, cpu, playing = 0, 0, true
	serve(-1)
	showStatus()
	show()
	print("start")
end

local function point(forYou)
	if forYou then you += 1 else cpu += 1 end
	print("point", forYou and "you" or "cpu", you, cpu)
	if you >= WIN or cpu >= WIN then
		playing = false
		print("match", you, cpu)
	end
	serve(forYou and 1 or -1)
	showStatus()
end

-- Off the paddle at an angle set by where it hit: the edge sends it steeper.
local function bounce(paddleY, direction)
	local offset = ((by + BALL / 2) - (paddleY + PADDLE_H / 2)) / (PADDLE_H / 2)
	vx = math.abs(vx) * direction * 1.04
	vy = math.clamp(offset, -1, 1) * BALL_SPEED * 0.8
end

local function update(dt)
	if In.W.Value then left -= PLAYER_SPEED * dt end
	if In.S.Value then left += PLAYER_SPEED * dt end
	left = math.clamp(left, 0, FIELD_H - PADDLE_H)

	local target = by + BALL / 2 - PADDLE_H / 2
	right += math.clamp(target - right, -CPU_SPEED * dt, CPU_SPEED * dt)
	right = math.clamp(right, 0, FIELD_H - PADDLE_H)

	bx += vx * dt
	by += vy * dt
	if by < 0 then by, vy = 0, math.abs(vy) end
	if by > FIELD_H - BALL then by, vy = FIELD_H - BALL, -math.abs(vy) end

	if vx < 0 and bx <= LEFT_X + PADDLE_W and bx >= LEFT_X - BALL and by + BALL >= left and by <= left + PADDLE_H then
		bx = LEFT_X + PADDLE_W
		bounce(left, 1)
		print("hit", "you")
	elseif vx > 0 and bx + BALL >= RIGHT_X and bx <= RIGHT_X + PADDLE_W and by + BALL >= right and by <= right + PADDLE_H then
		bx = RIGHT_X - BALL
		bounce(right, -1)
	end

	if bx < -BALL then point(false) elseif bx > FIELD_W then point(true) end
	bx = math.clamp(bx, -BALL, FIELD_W)
end

In.Space.Pressed:Connect(function()
	if not playing then newMatch() end
end)
In.Active.Changed:Connect(function() showStatus() end)

newMatch()
Chip.Every(FRAME, function(dt)
	if not playing then return end
	update(dt)
	show()
end)
```

## Tetris

```lua
--@name Tetris
-- 10 by 14 cells in a grid of characters: wire Screen to a Text Screen's Text, and that one wire is
-- the whole picture, the status line above the board. A and D move, W turns, S drops faster while
-- held, Space drops at once (and starts again after a game over). Pieces, if set, is a fixed order
-- of piece letters (IOTJLSZ) to practise with, and setting it starts a new game; empty means random.
local In = Chip.Inputs {
	W = PortType.Boolean, A = PortType.Boolean, S = PortType.Boolean, D = PortType.Boolean, Space = PortType.Boolean,
	Active = PortType.Boolean, Seed = PortType.Number, Pieces = PortType.String,
}
local Out = Chip.Outputs { Screen = PortType.String, Score = PortType.Number }

local WIDTH, HEIGHT, FRAME = 10, 14, 0.05
-- Cells are ■ and ◻: the screen's font draws them equally wide (34.5 px each at size 20, measured
-- in the editor), while □ and ● are narrower and shifted the rows against each other.
local FILLED, EMPTY = "■", "◻"
local FULL = string.rep(FILLED, WIDTH)
local LETTERS = "IOTJLSZ"
local POINTS = { 100, 300, 500, 800 }
local SHAPES = {
	{ { -1, 0 }, { 0, 0 }, { 1, 0 }, { 2, 0 } },
	{ { 0, 0 }, { 1, 0 }, { 0, 1 }, { 1, 1 } },
	{ { -1, 0 }, { 0, 0 }, { 1, 0 }, { 0, 1 } },
	{ { -1, 0 }, { 0, 0 }, { 1, 0 }, { 1, 1 } },
	{ { -1, 0 }, { 0, 0 }, { 1, 0 }, { -1, 1 } },
	{ { 0, 0 }, { 1, 0 }, { -1, 1 }, { 0, 1 } },
	{ { -1, 0 }, { 0, 0 }, { 0, 1 }, { 1, 1 } },
}
-- Where a turned piece may go when its own place is taken: a small wall kick.
local KICKS = { 0, -1, 1, -2, 2 }
-- The settled cells. The falling piece is set into them for a picture and taken out again.
local board = Grid.Create(WIDTH, HEIGHT, EMPTY)

local random = 1
local function roll(n)
	random = (random * 75 + 74) % 65537
	return random % n + 1
end

local piece, kind, px, py, score, lines, alive, fallEvery, sinceFall, dealt

local function fits(cells, x, y)
	for _, c in ipairs(cells) do
		local cx, cy = x + c[1], y + c[2]
		if cx < 1 or cx > WIDTH or cy > HEIGHT then return false end
		if cy >= 1 and board:Get(cx, cy) == FILLED then return false end
	end
	return true
end

local function status()
	if not alive then return `GAME OVER  {score}  ·  SPACE` end
	return In.Active.Value and `LINES {lines}  ·  {score}` or "SIT DOWN TO PLAY"
end

local function mark(cell)
	for _, c in ipairs(piece) do board:Set(px + c[1], py + c[2], cell) end
end

-- A piece that found no room at the top lies over settled cells: taking it out again would empty them.
local function draw()
	if alive then mark(FILLED) end
	Out.Screen.Value = status() .. "\n" .. board.Text
	if alive then mark(EMPTY) end
end

local function nextKind()
	local order = In.Pieces.Value
	dealt += 1
	if #order > 0 then
		local at = (dealt - 1) % #order + 1
		local letter = order:sub(at, at):upper()
		for index = 1, #LETTERS do
			if LETTERS:sub(index, index) == letter then return index end
		end
	end
	return roll(7)
end

local function spawn()
	kind = nextKind()
	piece = {}
	for i, c in ipairs(SHAPES[kind]) do piece[i] = { c[1], c[2] } end
	px, py = 5, 1
	print("piece", LETTERS:sub(kind, kind))
	if not fits(piece, px, py) then
		alive = false
		print("over", score)
	end
end

local function lock()
	mark(FILLED)
	local cleared, y = 0, HEIGHT
	while y >= 1 do
		if board:GetRow(y) == FULL then
			board:RemoveRow(y)
			cleared += 1
		else
			y -= 1
		end
	end
	if cleared > 0 then
		lines += cleared
		score += POINTS[cleared]
		Out.Score.Value = score
		fallEvery = math.max(0.1, 0.5 - math.floor(lines / 5) * 0.05)
		print("lines", cleared, score)
	end
	spawn()
	draw()
end

local function move(x, y)
	if not alive or not In.Active.Value or not fits(piece, px + x, py + y) then return false end
	px, py = px + x, py + y
	draw()
	return true
end

local function fall()
	if not move(0, 1) then lock() end
end

local function turn()
	if not alive or not In.Active.Value or kind == 2 then return end
	local turned = {}
	for i, c in ipairs(piece) do turned[i] = { -c[2], c[1] } end
	for _, kick in ipairs(KICKS) do
		if fits(turned, px + kick, py) then
			piece, px = turned, px + kick
			draw()
			return
		end
	end
end

local function reset()
	random = math.floor(In.Seed.Value) % 65537 + 1
	board:Fill()
	score, lines, alive, fallEvery, sinceFall, dealt = 0, 0, true, 0.5, 0, 0
	Out.Score.Value = 0
	spawn()
	draw()
	print("start")
end

In.A.Pressed:Connect(function() move(-1, 0) end)
In.D.Pressed:Connect(function() move(1, 0) end)
In.W.Pressed:Connect(turn)
In.Space.Pressed:Connect(function()
	if not alive then reset() return end
	if not In.Active.Value then return end
	-- Find the floor first and draw once: drawing every row on the way down cost more than a tick.
	while fits(piece, px, py + 1) do py += 1 end
	lock()
end)
In.Active.Changed:Connect(function() draw() end)
-- A new order of pieces is a new game, dealt from its first letter.
In.Pieces.Changed:Connect(function() reset() end)

reset()
Chip.Every(FRAME, function(dt)
	if not alive or not In.Active.Value then return end
	sinceFall += dt
	if In.S.Value or sinceFall >= fallEvery then
		sinceFall = 0
		fall()
	end
end)
```
