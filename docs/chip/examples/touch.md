# Examples: touch

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/touch`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Touch 1: Button

```lua
--@name Touch 1: Button
-- Step 1 of 3 in examples/touch. Shows: a button drawn on a Chip Screen that a touch switches.
-- Try it: wire a Chip Screen's Link into Screen, look at the button and press the use key; On follows.
-- Next: 2_areas_and_hold adds several areas, a bar set by where it is touched, and holding.
local Screen = Chip.Input("Screen", PortType.Screen)
local On = Chip.Output("On", PortType.Boolean)

local X, Y, W, H = 156, 132, 200, 120
local on = false

local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(12, 18, 32))
	Render.SetColor(on and Color.FromBytes(60, 200, 110) or Color.FromBytes(70, 76, 96))
	Render.DrawRoundedRect(X, Y, W, H, 24)
	Render.SetColor(Color.White)
	Render.SetTextAlign(TextAlign.Center)
	Render.DrawText(X + W / 2, Y + 40, on and "ON" or "OFF", 36)
	Screen.Value:Show(Render.Frame())
end

-- Touched says where on the canvas, in its units: the button is hit inside its rectangle.
local function touch(x, y)
	if x < X or x > X + W or y < Y or y > Y + H then return end
	on = not on
	On.Value = on
	show()
end

-- The event is the screen's, not the input's: connect anew when another screen is wired in.
local touches
local function listen()
	if touches then touches:Disconnect() end
	touches = Screen.Value and Screen.Value.Touched:Connect(touch)
	show()
end
Screen.Changed:Connect(listen)
listen()
```

## Touch 2: Areas and hold

```lua
--@name Touch 2: Areas and hold
-- Step 2 of 3 in examples/touch. Shows: several touch areas, a bar set by where it is touched, buttons
-- that repeat while the use key is held, and who touched.
-- Try it: wire a Chip Screen's Link into Screen. Touch the bar, or hold - and +; Level follows.
-- Next: 3_music_player adds a whole player: a list, seeking and live values.
local Screen = Chip.Input("Screen", PortType.Screen)
local Level = Chip.Output("Level", PortType.Number)

-- Every area is x, y, w, h: one function tests them all.
local BAR, MINUS, PLUS = { 56, 130, 400, 36 }, { 56, 210, 90, 70 }, { 366, 210, 90, 70 }
local REPEAT, STEP = 0.1, 0.02

local level, last, held = 0.5, "nobody yet", nil

local function inside(area, x, y)
	return x >= area[1] and x <= area[1] + area[3] and y >= area[2] and y <= area[2] + area[4]
end

local function box(area, color, label)
	Render.SetColor(color)
	Render.DrawRoundedRect(area[1], area[2], area[3], area[4], 8)
	Render.SetColor(Color.White)
	if label then Render.DrawText(area[1] + area[3] / 2, area[2] + 14, label, 36) end
end

local function show()
	if not Screen.Value then return end
	Render.Clear(Color.FromBytes(12, 18, 32))
	Render.SetTextAlign(TextAlign.Center)
	box(BAR, Color.FromBytes(40, 48, 70))
	Render.SetColor(Color.Orange)
	Render.DrawRoundedRect(BAR[1], BAR[2], BAR[3] * level, BAR[4], 8)
	box(MINUS, Color.FromBytes(70, 76, 96), "-")
	box(PLUS, Color.FromBytes(70, 76, 96), "+")
	Render.DrawText(256, 70, `{math.round(level * 100)} %`, 32)
	Render.DrawText(256, 330, `last touched by {last}`, 18)
	Screen.Value:Show(Render.Frame())
end

local function setLevel(value)
	level = math.clamp(value, 0, 1)
	Level.Value = level
	show()
end

-- A held touch does not move: Touching stays true until the player lets go, so a task repeats.
local function hold(step)
	held = task.spawn(function()
		while Screen.Value and Screen.Value.Touching do
			setLevel(level + step)
			task.wait(REPEAT)
		end
	end)
end

-- The third value is who touched; nil on a server that lets chips see no players.
local function touch(x, y, player)
	last = player and player.Name or "someone"
	-- A hold takes its first step at once and shows the picture with it.
	if inside(MINUS, x, y) then return hold(-STEP) end
	if inside(PLUS, x, y) then return hold(STEP) end
	if inside(BAR, x, y) then level = (x - BAR[1]) / BAR[3] end
	setLevel(level)
end

-- Released ends the hold at once; without it the task would only end at its next turn.
local function release()
	if held then task.cancel(held) end
	held = nil
end

local touches, releases
local function listen()
	if touches then touches:Disconnect() end
	if releases then releases:Disconnect() end
	touches = Screen.Value and Screen.Value.Touched:Connect(touch)
	releases = Screen.Value and Screen.Value.Released:Connect(release)
	show()
end
Screen.Changed:Connect(listen)
listen()
```

## Touch 3: Music player

```lua
--@name Touch 3: Music player
-- Step 3 of 3 in examples/touch. Shows: a whole music player on a Chip Screen, every part of it
-- touched: buttons, bars that take their value from where they are touched, and a list.
-- Try it: wire a Chip Screen's Link into Screen, and Pitch, Note and Volume into a Sound Emitter
-- (Note into its Play). Touch the play button, previous and next, the progress bar to jump, the
-- volume bar, or a song.
-- The picture goes to the players once per touch or song. What moves in it (the progress, the
-- disc, the bars, the clock) are live values: every screen moves them by itself.
local Screen = Chip.Input("Screen", PortType.Screen)
local Pitch, Note, Volume = Chip.Output("Pitch", PortType.Number), Chip.Output("Note", PortType.Trigger), Chip.Output("Volume", PortType.Number)

local FRAME = 0.05
-- Radians a second the disc turns, and how long a bar takes to fall.
local SPIN, FALL = 3.5, 0.5
-- Public domain tunes as MIDI note and length in beats, one pair after another; 0 is a rest.
local SONGS = {
	{ name = "Ode to Joy", artist = "Ludwig van Beethoven", bpm = 150, color = { 255, 120, 80 }, notes = {
		64, 1, 64, 1, 65, 1, 67, 1, 67, 1, 65, 1, 64, 1, 62, 1, 60, 1, 60, 1, 62, 1, 64, 1, 64, 1.5, 62, 0.5, 62, 2,
		64, 1, 64, 1, 65, 1, 67, 1, 67, 1, 65, 1, 64, 1, 62, 1, 60, 1, 60, 1, 62, 1, 64, 1, 62, 1.5, 60, 0.5, 60, 2 } },
	{ name = "Für Elise", artist = "Ludwig van Beethoven", bpm = 140, color = { 120, 170, 255 }, notes = {
		76, 0.5, 75, 0.5, 76, 0.5, 75, 0.5, 76, 0.5, 71, 0.5, 74, 0.5, 72, 0.5, 69, 1.5, 0, 0.5,
		60, 0.5, 64, 0.5, 69, 0.5, 71, 1.5, 0, 0.5, 64, 0.5, 68, 0.5, 71, 0.5, 72, 1.5, 0, 0.5,
		64, 0.5, 76, 0.5, 75, 0.5, 76, 0.5, 75, 0.5, 76, 0.5, 71, 0.5, 74, 0.5, 72, 0.5, 69, 1.5, 0, 0.5,
		60, 0.5, 64, 0.5, 69, 0.5, 71, 1.5, 0, 0.5, 64, 0.5, 72, 0.5, 71, 0.5, 69, 2 } },
	{ name = "Twinkle Twinkle", artist = "Traditional", bpm = 120, color = { 250, 200, 90 }, notes = {
		60, 1, 60, 1, 67, 1, 67, 1, 69, 1, 69, 1, 67, 2, 65, 1, 65, 1, 64, 1, 64, 1, 62, 1, 62, 1, 60, 2 } },
	{ name = "Frère Jacques", artist = "Traditional", bpm = 132, color = { 110, 220, 160 }, notes = {
		60, 1, 62, 1, 64, 1, 60, 1, 60, 1, 62, 1, 64, 1, 60, 1, 64, 1, 65, 1, 67, 2, 0, 1, 64, 1, 65, 1, 67, 2 } },
}

-- Where things are on the 512 by 384 screen: x, y, width, height for the touch areas.
local COVER_X, COVER_Y, COVER = 24, 30, 136
-- The disc sits right of the cover so its turning mark, drawn over the still picture, never
-- lands on the cover.
local DISC_X, DISC_Y, DISC = 186, 98, 60
local TEXT_X = 252
local BARS, BAR_X, BAR_Y, BAR_STEP, BAR_W, BAR_H = 16, 252, 172, 15, 10, 54
local SEEK = { 24, 186, 464, 30 }
local PLAY_X, CONTROLS_Y, PLAY_R, SKIP = 256, 252, 26, 64
local VOLUME = { 404, 238, 84, 28 }
local CARDS_Y, CARD_W, CARD_H, CARD_GAP = 290, 110, 80, 8

local track, playing, volume, played, noteIndex, untilNext, length
-- The picture changes only on a touch or a new song; a live value needs no picture.
local dirty = true
local angle = 0
local progress, elapsed, spin = Render.Live(0), Render.Live("0:00"), Render.Live(0)
local levels = {}
for i = 1, BARS do levels[i] = Render.Live(0) end

local function lengthOf(song)
	local beats = 0
	for i = 2, #song.notes, 2 do beats += song.notes[i] end
	return beats * 60 / song.bpm
end

local function clock(seconds)
	local whole = math.floor(seconds)
	return string.format("%d:%02d", whole // 60, whole % 60)
end

local function inside(area, x, y)
	return x >= area[1] and x <= area[1] + area[3] and y >= area[2] and y <= area[2] + area[4]
end

-- The colour of the song, darker or lighter by a factor, and how opaque.
local function tint(song, factor, alpha)
	local c = song.color
	Render.SetColor(Color.FromBytes(math.min(c[1] * factor, 255), math.min(c[2] * factor, 255), math.min(c[3] * factor, 255), alpha or 255))
end

local function choose(index)
	track = (index - 1) % #SONGS + 1
	played, noteIndex, untilNext = 0, 1, 0
	length = lengthOf(SONGS[track])
	dirty = true
	print("track", track)
end

-- Jumps to a time: the notes before it are skipped, the one it falls in plays from its start.
local function seek(seconds)
	local song = SONGS[track]
	choose(track)
	local at = 0
	while noteIndex <= #song.notes do
		local beat = song.notes[noteIndex + 1] * 60 / song.bpm
		if at + beat > seconds then break end
		at += beat
		noteIndex += 2
	end
	played = at
	print("seek", math.floor(at * 10) / 10)
end

local function setVolume(value)
	volume = math.clamp(math.round(value * 20) / 20, 0, 1)
	Volume.Value = volume
	print("volume", volume)
end

local function pulse(midi)
	local center = (midi - 58) / 22 * (BARS - 1) + 1
	for i = 1, BARS do
		local d = (i - center) / 3
		local level = 1 / (1 + d * d)
		-- The screens let the bar fall; the chip never draws it again.
		if level > 0.3 then levels[i]:Glide(0, FALL, level) end
	end
end

-- Tells the screens how the picture moves from here on: while a song plays, the progress runs
-- to its end and the disc turns for as long, without another word from the chip.
local function move()
	local share = length > 0 and math.min(played / length, 1) or 0
	if playing then
		local left = math.max(length - played, 0)
		progress:Glide(1, left, share)
		spin:Glide(angle + SPIN * left, left, angle)
	else
		progress.Value = share
		spin.Value = angle
	end
end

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
		pulse(midi)
		print("note", midi)
	end
end

local function drawBackground(song)
	Render.Clear(Color.FromBytes(12, 12, 18))
	for i = 0, 5 do
		tint(song, 1, 34 - i * 6)
		Render.DrawRect(0, i * 30, 512, 30)
	end
end

local function drawDisc(song)
	Render.SetColor(Color.FromBytes(8, 8, 10))
	Render.DrawCircle(DISC_X, DISC_Y, DISC)
	Render.SetColor(Color.FromBytes(34, 34, 40))
	for r = DISC - 8, 30, -8 do Render.DrawCircleOutline(DISC_X, DISC_Y, r) end
	tint(song, 1)
	Render.DrawCircle(DISC_X, DISC_Y, 20)
	Render.SetColor(Color.FromBytes(255, 255, 255, 210))
	Render.DrawLine(DISC_X, DISC_Y, spin:Cos(18, DISC_X), spin:Sin(18, DISC_Y), 3)
end

local function drawCover(song)
	for i = 0, 3 do
		tint(song, 0.45 + i * 0.2)
		Render.DrawRect(COVER_X, COVER_Y + i * COVER / 4, COVER, COVER / 4 + 1)
	end
	tint(song, 1.5, 160)
	Render.DrawCircle(COVER_X + COVER * 0.68, COVER_Y + COVER * 0.36, 30)
	Render.SetColor(Color.FromBytes(12, 12, 18, 150))
	Render.DrawTriangle(COVER_X, COVER_Y + COVER, COVER_X + COVER * 0.45, COVER_Y + COVER * 0.5, COVER_X + COVER * 0.9, COVER_Y + COVER)
	Render.SetColor(Color.FromBytes(255, 255, 255, 60))
	Render.DrawRectOutline(COVER_X, COVER_Y, COVER, COVER, 1)
end

local function drawTitle(song)
	tint(song, 1.2)
	Render.DrawText(TEXT_X, 34, playing and "NOW PLAYING" or "PAUSED", 12)
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.DrawText(TEXT_X, 52, song.name, 26)
	Render.SetColor(Color.FromBytes(160, 160, 175))
	Render.DrawText(TEXT_X, 88, song.artist, 15)
end

local function drawBars(song)
	tint(song, 1.1, 230)
	for i = 1, BARS do
		-- Top and height follow the same value with whole offsets, so the foot stays where it is.
		Render.DrawRect(BAR_X + (i - 1) * BAR_STEP, levels[i]:Map(-BAR_H, BAR_Y - 3), BAR_W, levels[i]:Map(BAR_H, 3))
	end
end

local function drawProgressTrack()
	Render.SetColor(Color.FromBytes(48, 48, 60))
	Render.DrawRect(SEEK[1], SEEK[2] + 12, SEEK[3], 5)
	Render.SetColor(Color.FromBytes(150, 150, 165))
	Render.DrawText(SEEK[1] + SEEK[3] - 30, SEEK[2] + 24, clock(length), 12)
end

local function drawProgress(song)
	local y, w = SEEK[2] + 12, SEEK[3]
	tint(song, 1)
	Render.DrawRect(SEEK[1], y, progress:Map(w), 5)
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.DrawCircle(progress:Map(w, SEEK[1]), y + 2, 7)
	Render.SetColor(Color.FromBytes(150, 150, 165))
	Render.DrawText(SEEK[1], y + 12, elapsed, 12)
end

local function drawControls(song)
	local y = CONTROLS_Y
	Render.SetColor(Color.FromBytes(220, 220, 230))
	local px = PLAY_X - SKIP
	Render.DrawRect(px - 11, y - 10, 4, 20)
	Render.DrawTriangle(px + 9, y - 10, px + 9, y + 10, px - 7, y)
	local nx = PLAY_X + SKIP
	Render.DrawRect(nx + 7, y - 10, 4, 20)
	Render.DrawTriangle(nx - 9, y - 10, nx - 9, y + 10, nx + 7, y)
	tint(song, 1, 60)
	Render.DrawCircle(PLAY_X, y, PLAY_R + 6)
	tint(song, 1)
	Render.DrawCircle(PLAY_X, y, PLAY_R)
	Render.SetColor(Color.FromBytes(12, 12, 18))
	if playing then
		Render.DrawRect(PLAY_X - 9, y - 11, 6, 22)
		Render.DrawRect(PLAY_X + 3, y - 11, 6, 22)
	else
		Render.DrawTriangle(PLAY_X - 7, y - 12, PLAY_X - 7, y + 12, PLAY_X + 12, y)
	end
	Render.SetColor(Color.FromBytes(150, 150, 165))
	Render.DrawText(24, y - 8, `TRACK {track} / {#SONGS}`, 12)
end

local function drawVolume(song)
	local x, y, w = VOLUME[1], VOLUME[2] + 12, VOLUME[3]
	Render.SetColor(Color.FromBytes(220, 220, 230))
	Render.DrawRect(x - 26, y - 3, 6, 9)
	Render.DrawTriangle(x - 22, y + 1, x - 12, y - 8, x - 12, y + 10)
	Render.SetColor(Color.FromBytes(48, 48, 60))
	Render.DrawRect(x, y, w, 4)
	tint(song, 1)
	Render.DrawRect(x, y, w * volume, 4)
	Render.SetColor(Color.FromBytes(255, 255, 255))
	Render.DrawCircle(x + w * volume, y + 2, 6)
end

local function cardX(i)
	return 24 + (i - 1) * (CARD_W + CARD_GAP)
end

local function drawCards()
	for i = 1, #SONGS do
		local song = SONGS[i]
		local x, current = cardX(i), i == track
		if current then tint(song, 0.35) else Render.SetColor(Color.FromBytes(26, 26, 36)) end
		Render.DrawRect(x, CARDS_Y, CARD_W, CARD_H)
		tint(song, current and 1.2 or 0.8)
		Render.DrawRect(x + 10, CARDS_Y + 10, 22, 22)
		if current then
			Render.DrawRectOutline(x, CARDS_Y, CARD_W, CARD_H, 2)
			Render.SetColor(Color.FromBytes(12, 12, 18))
			Render.DrawTriangle(x + 17, CARDS_Y + 15, x + 17, CARDS_Y + 27, x + 27, CARDS_Y + 21)
		end
		Render.SetColor(Color.FromBytes(current and 255 or 200, current and 255 or 200, current and 255 or 210))
		Render.DrawText(x + 10, CARDS_Y + 40, song.name, 12)
		Render.SetColor(Color.FromBytes(130, 130, 145))
		Render.DrawText(x + 10, CARDS_Y + 58, clock(lengthOf(song)), 11)
	end
end

local function drawPicture(song)
	drawBackground(song)
	drawDisc(song)
	drawCover(song)
	drawTitle(song)
	drawBars(song)
	drawProgressTrack()
	drawProgress(song)
	drawControls(song)
	drawVolume(song)
	drawCards()
end

-- The picture after a touch or a new song. The live values in it follow by themselves: the
-- screen is told the few that changed, never the picture again.
local function show()
	drawPicture(SONGS[track])
	move()
	local picture = Render.Frame()
	if Screen.Value then Screen.Value:Show(picture) end
	dirty = false
end

local function touch(x, y)
	dirty = true
	if (x - PLAY_X) ^ 2 + (y - CONTROLS_Y) ^ 2 <= (PLAY_R + 8) ^ 2 then
		playing = not playing
		if not playing then
			for i = 1, BARS do levels[i].Value = 0 end
		end
		print(playing and "play" or "pause", track)
	elseif math.abs(x - (PLAY_X + SKIP)) <= 22 and math.abs(y - CONTROLS_Y) <= 22 then
		choose(track + 1)
	elseif math.abs(x - (PLAY_X - SKIP)) <= 22 and math.abs(y - CONTROLS_Y) <= 22 then
		-- As on any player: back to the start first, to the song before only from its start.
		if played > 2 then choose(track) else choose(track - 1) end
	elseif inside(SEEK, x, y) then
		seek((x - SEEK[1]) / SEEK[3] * length)
	elseif inside(VOLUME, x, y) then
		setVolume((x - VOLUME[1]) / VOLUME[3])
	elseif y >= CARDS_Y and y <= CARDS_Y + CARD_H then
		for i = 1, #SONGS do
			if x >= cardX(i) and x <= cardX(i) + CARD_W then choose(i) end
		end
	end
end

-- The screen tells its touches itself, to the one wired in right now.
local touches
local function listen()
	if touches then touches:Disconnect() end
	touches = Screen.Value and Screen.Value.Touched:Connect(touch)
	dirty = true
end
Screen.Changed:Connect(listen)
listen()

playing = false
setVolume(0.6)
choose(1)
while true do
	local dt = task.wait(FRAME)
	if playing then
		play(dt)
		angle += dt * SPIN
	end
	local shown = clock(played)
	if shown ~= elapsed.Value then
		elapsed.Value = shown
	end
	if dirty then show() end
end
```
