# Examples: tasks

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/tasks`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Tasks 1: Blinker

```lua
--@name Tasks 1: Blinker
-- Step 1 of 3 in examples/tasks. Shows: a loop that waits, the plainest way to do something
-- again and again.
-- Try it: wire a Button in toggle mode into On and Light into a Lamp: it blinks while On is true.
-- Next: 2_door_timer adds tasks that begin later, can be called off, and a beat that stops.
local On = Chip.Input("On", PortType.Boolean)
local Light = Chip.Output("Light", PortType.Boolean)

local SECONDS = 0.5

-- A script runs from top to bottom once. This loop keeps it running for as long as the chip
-- lives, and the wait in it is what makes that cheap: while a chip waits it costs nothing. A
-- loop without a wait would spend the chip's whole budget and stop it.
local lit = false
while true do
	lit = On.Value and not lit
	Light.Value = lit
	-- Goes on after so many seconds, at the next tick at the earliest.
	task.wait(SECONDS)
end
```

## Tasks 2: Door timer

```lua
--@name Tasks 2: Door timer
-- Step 2 of 3 in examples/tasks. Shows: task.delay and task.cancel for "later, unless", and
-- Chip.Every for a beat that is switched off when it has nothing to do.
-- Try it: wire a Button into Open, a Button in toggle mode into Hold, Door into a Lamp and Left
-- into a Display. A press opens the door for 5 seconds while Left counts down; a press while it
-- is open starts the time anew; Hold keeps it open until it is switched off again.
-- Next: 3_traffic_light runs several such sequences side by side.
local Open = Chip.Input("Open", PortType.Trigger)
local Hold = Chip.Input("Hold", PortType.Boolean)
local Door = Chip.Output("Door", PortType.Boolean)
local Left = Chip.Output("Left", PortType.Number)

local OPEN_SECONDS, BEAT = 5, 0.25

-- The task that will close the door and the beat that counts down; nil while there is none.
local closing, beat
local left = 0

-- Stops both, whatever state they are in: every way through this script begins here.
local function halt()
	-- A delayed task that is cancelled in time never begins.
	if closing then task.cancel(closing) end
	-- A connection's Disconnect ends what it stands for: here the beat.
	if beat then beat:Disconnect() end
	closing, beat = nil, nil
end

local function close()
	halt()
	left = 0
	Door.Value, Left.Value = false, 0
end

local function open()
	if Hold.Value then return end

	-- A press while the door is open calls the old closing off and starts a new one.
	halt()
	left = OPEN_SECONDS
	Door.Value, Left.Value = true, left
	-- Runs close after so many seconds, as a task of its own; the script goes on at once.
	closing = task.delay(OPEN_SECONDS, close)
	-- Runs the function again and again, with the seconds since its last turn. It only exists
	-- while the door is open: a closed door has no beat and costs nothing.
	beat = Chip.Every(BEAT, function(dt)
		left = math.max(0, left - dt)
		Left.Value = math.round(left, 1)
	end)
end

Open.Changed:Connect(open)

-- Held open: nothing is due any more, so nothing needs to run.
Hold.Pressed:Connect(function()
	halt()
	Door.Value, Left.Value = true, OPEN_SECONDS
end)
-- Let go, the door gets its full time once more.
Hold.Released:Connect(open)
```

## Tasks 3: Traffic light

```lua
--@name Tasks 3: Traffic light
-- Step 3 of 3 in examples/tasks. Shows: sequences that run side by side, each written as plain
-- steps in order, started with task.spawn, asked with Status and ended with task.cancel.
-- Try it: wire Red, Amber, Green, Walk and Wait into Lamps, a Button into Request and a Button
-- in toggle mode into Night. Cars have green until someone presses Request; Wait blinks until
-- they may walk, and Walk blinks when their time runs out. Night flashes amber and nothing
-- else. Phase names the step the crossing is at.
local In = Chip.Inputs { Request = PortType.Trigger, Night = PortType.Boolean }
local Out = Chip.Outputs {
	Red = PortType.Boolean, Amber = PortType.Boolean, Green = PortType.Boolean,
	Walk = PortType.Boolean, Wait = PortType.Boolean, Phase = PortType.String,
}

-- Seconds: how long each step of a round lasts, how fast a lamp blinks, how often the round
-- looks for a request.
local MIN_GREEN, AMBER, CLEAR, WALK, HURRY, BLINK, LOOK = 3, 1, 1, 3, 1.5, 0.25, 0.1

local requested = false
-- The tasks at work: the crossing's round, the blinking end of Walk, the Wait lamp, the
-- night's flashing. Kept so that they can be asked and ended.
local round, hurry, waiting, flashing

local function cars(red, amber, green, phase)
	Out.Red.Value, Out.Amber.Value, Out.Green.Value = red, amber, green
	Out.Phase.Value = phase
end

-- Blinks a lamp for good. It never ends by itself: whoever started it cancels it.
local function blink(lamp)
	while true do
		lamp.Value = not lamp.Value
		task.wait(BLINK)
	end
end

-- One round of the crossing after the other, as what happens in order. Each wait lets the
-- other tasks have their turn, and only a wait does: nothing cuts in between two lines.
local function rounds()
	while true do
		cars(false, false, true, "cars go")
		task.wait(MIN_GREEN)
		-- Green stays until someone asks. Looking ten times a second costs a few steps; a
		-- handler on Chip.Tick would look every single tick and pay for each one.
		while not requested do task.wait(LOOK) end

		cars(false, true, false, "cars stop")
		task.wait(AMBER)
		cars(true, false, false, "all red")
		task.wait(CLEAR)

		-- The Wait lamp's task sees this at its next turn and ends by itself.
		requested = false
		Out.Walk.Value, Out.Phase.Value = true, "walk"
		task.wait(WALK)
		-- task.spawn runs blink at once, with Out.Walk as its argument, up to its first wait.
		-- From here two tasks run: this one counts the time, that one blinks.
		hurry = task.spawn(blink, Out.Walk)
		Out.Phase.Value = "hurry"
		task.wait(HURRY)
		-- A task that waits ends the moment it is cancelled.
		task.cancel(hurry)
		Out.Walk.Value = false

		cars(true, true, false, "get ready")
		task.wait(CLEAR)
	end
end

-- Running or waiting: a task that is neither has ended, by itself (Done) or by a cancel.
local function isAlive(task_)
	return task_ ~= nil and (task_.Status == TaskStatus.Running or task_.Status == TaskStatus.Waiting)
end

local function stop(task_)
	if isAlive(task_) then task.cancel(task_) end
end

local function day()
	stop(flashing)
	Out.Amber.Value = false
	round = task.spawn(rounds)
end

local function night()
	-- The round ends wherever it waits and never reaches its next line; the tasks it and the
	-- button started are not its children and have to be ended as well.
	stop(round)
	stop(hurry)
	stop(waiting)
	requested = false
	Out.Walk.Value, Out.Wait.Value = false, false
	cars(false, false, false, "night")
	flashing = task.spawn(blink, Out.Amber)
end

In.Request.Changed:Connect(function()
	if In.Night.Value then return end

	requested = true
	-- A second press while the lamp still blinks must not start a second blinker.
	if isAlive(waiting) then return end
	waiting = task.spawn(function()
		while requested do
			Out.Wait.Value = not Out.Wait.Value
			task.wait(BLINK)
		end
		Out.Wait.Value = false
	end)
end)

In.Night.Pressed:Connect(night)
In.Night.Released:Connect(day)

if In.Night.Value then night() else day() end
```
