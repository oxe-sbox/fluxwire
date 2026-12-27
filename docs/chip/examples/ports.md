# Examples: ports

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/ports`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Ports 1: Doubler

```lua
--@name Ports 1: Doubler
-- Step 1 of 3 in examples/ports. Shows: one input, one output, and the event that joins them.
-- Try it: wire a number (a Constant, a Dial) into A and Out into a Display: Out is always twice A.
-- Next: 2_counter adds triggers, the two edges of a boolean and ports declared together.

-- A port is declared at the top of the script with its name and type written out: the game
-- reads the ports from the text, before the script ever runs.
local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)

-- Changed runs each time the wire brings a new value. In between nothing runs: a chip that
-- only listens costs nothing while its inputs rest.
A.Changed:Connect(function(value)
	Out.Value = value * 2
end)

-- No change has happened yet, so the output gets its first value by hand.
Out.Value = A.Value * 2
```

## Ports 2: Counter

```lua
--@name Ports 2: Counter
-- Step 2 of 3 in examples/ports. Shows: trigger ports, the two edges of a boolean, and several
-- ports declared in one go.
-- Try it: wire Buttons into Count and Reset and a Button in toggle mode into Lock. Every press
-- of Count adds Step (1 if nothing is wired), and Full pulses each time Total reaches the next
-- multiple of 10. While Lock is on, presses are only noted. State says which it is.
-- Next: 3_combination_lock makes a state machine of such ports, with a timeout.

-- Chip.Inputs and Chip.Outputs declare several ports at once, in the order written, and give
-- a table of them by name: In.Count, Out.Total.
local In = Chip.Inputs {
	Count = PortType.Trigger, Reset = PortType.Trigger,
	Lock = PortType.Boolean, Step = PortType.Number,
}
local Out = Chip.Outputs { Total = PortType.Number, Full = PortType.Trigger, State = PortType.String }

local FULL = 10
local total, ignored = 0, 0

local function show()
	Out.Total.Value = total
	Out.State.Value = if In.Lock.Value then `locked, {ignored} ignored` else `counting, full every {FULL}`
end

-- A trigger carries nothing worth reading: its Changed is the pulse itself.
In.Count.Changed:Connect(function()
	if In.Lock.Value then
		ignored += 1
	else
		-- An input is read where it is needed, no event required. An unwired number is 0.
		local step = if In.Step.Value ~= 0 then In.Step.Value else 1
		local before = total
		total += step
		-- A trigger output is pulsed, not assigned.
		if total // FULL > before // FULL then Out.Full:Pulse() end
	end
	show()
end)

In.Reset.Changed:Connect(function()
	total = 0
	show()
end)

-- Changed would run on both edges of a boolean. Pressed runs when it becomes true, Released
-- when it becomes false: no "if value then" needed.
In.Lock.Pressed:Connect(function()
	ignored = 0
	show()
end)
In.Lock.Released:Connect(show)

show()
```

## Ports 3: Combination lock

```lua
--@name Ports 3: Combination lock
-- Step 3 of 3 in examples/ports. Shows: a state machine over several ports, with timeouts and
-- a master switch.
-- Try it: wire a Button in toggle mode into Power, a Dial into Digit and Buttons into Enter
-- and Clear. Set Digit and press Enter, four times: 4 8 2 1 turns Open on for a few seconds. A
-- code left half-typed is forgotten, three wrong codes block the lock for a while. Status says
-- what the lock waits for.
local In = Chip.Inputs {
	Power = PortType.Boolean, Digit = PortType.Number,
	Enter = PortType.Trigger, Clear = PortType.Trigger,
}
local Out = Chip.Outputs {
	Open = PortType.Boolean, Status = PortType.String,
	Wrong = PortType.Trigger, Tries = PortType.Number,
}

-- The chip's switch: while Power is false no handler of the other inputs runs. Power's own
-- events still do, which is how Status can say OFF.
Chip.ActiveWhile(In.Power)

local CODE = { 4, 8, 2, 1 }
local TYPE_SECONDS, OPEN_SECONDS, BLOCK_SECONDS, MAX_TRIES = 5, 3, 10, 3

-- The lock is in exactly one state at a time, and every handler asks which before it acts.
local IDLE, TYPING, OPEN, BLOCKED = "idle", "typing", "open", "blocked"
local state, typed, tries, timer = IDLE, {}, 0, nil

local function show()
	Out.Open.Value = state == OPEN
	Out.Tries.Value = tries
	if not In.Power.Value then
		Out.Status.Value = "OFF"
	elseif state == OPEN then
		Out.Status.Value = "OPEN"
	elseif state == BLOCKED then
		Out.Status.Value = `BLOCKED FOR {BLOCK_SECONDS} S`
	else
		-- A star for each digit typed, a dash for each still missing.
		Out.Status.Value = string.rep("*", #typed) .. string.rep("-", #CODE - #typed)
	end
end

-- Enters a state. One with a time limit starts the timer that leaves it again; the timer of
-- the state before is called off, so only one ever runs (examples/tasks/2_door_timer).
local function enter(newState, seconds)
	if timer then task.cancel(timer) end
	state, timer = newState, nil
	if newState ~= TYPING then typed = {} end
	if seconds then
		timer = task.delay(seconds, function()
			timer = nil
			enter(IDLE)
		end)
	end
	show()
end

local function isCode()
	for i = 1, #CODE do
		if typed[i] ~= CODE[i] then return false end
	end
	return true
end

In.Enter.Changed:Connect(function()
	if state == OPEN or state == BLOCKED then return end

	typed[#typed + 1] = math.floor(In.Digit.Value)
	if #typed < #CODE then
		-- Every digit starts the time anew.
		enter(TYPING, TYPE_SECONDS)
	elseif isCode() then
		tries = 0
		enter(OPEN, OPEN_SECONDS)
	else
		tries += 1
		Out.Wrong:Pulse()
		if tries >= MAX_TRIES then
			tries = 0
			enter(BLOCKED, BLOCK_SECONDS)
		else
			enter(IDLE)
		end
	end
end)

In.Clear.Changed:Connect(function()
	if state == TYPING then enter(IDLE) end
end)

In.Power.Changed:Connect(function(on)
	-- Switched off, the lock forgets what was typed and closes.
	if on then show() else enter(IDLE) end
end)

show()
```
