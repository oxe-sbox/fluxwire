# Examples: patterns

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/patterns`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Patterns 1: Read a command

```lua
--@name Patterns 1: Read a command
-- Step 1 of 3 in examples/patterns. Shows: string.match with captures, the classes %a %d %s %w,
-- the repeats + * ?, and ^ $ to bind a pattern to the whole text.
-- Try it: wire a Text Input into Command and the outputs into screens, then type "set speed 40",
-- "set light on" or "speed?". With nothing wired it reads three samples: read the console.
-- Next: 2_every_match walks through all the matches in a text.
local Command = Chip.Input("Command", PortType.String)
local Out = Chip.Outputs { Answer = PortType.String, Speed = PortType.Number, Light = PortType.Boolean }

local settings = { speed = 0, light = "off" }

local function read(text)
	-- ^ and $ make the pattern cover the whole text. %s* is any number of blanks, %s+ at least
	-- one, %a+ one or more letters, %w+ letters or digits. Each pair of brackets is a capture
	-- and gives one result.
	local name, value = string.match(text, "^%s*set%s+(%a+)%s+(%w+)%s*$")
	if name and settings[name] ~= nil then
		-- A capture is always text: tonumber turns "40" into 40 and gives nil for "on".
		settings[name] = tonumber(value) or value
		return `{name} is now {value}`
	end

	-- A % before a character takes it as itself, so %? is a question mark. The ? after it
	-- is the repeat "once or not at all".
	local asked = string.match(text, "^%s*(%a+)%??%s*$")
	if asked and settings[asked] ~= nil then return `{asked} is {settings[asked]}` end

	return `not understood: {text}`
end

local function answer(text)
	Out.Answer.Value = read(text)
	Out.Speed.Value = tonumber(settings.speed) or 0
	Out.Light.Value = settings.light == "on"
	print(Out.Answer.Value)
end
Command.Changed:Connect(answer)

answer("set speed 40")
answer("  set light on ")
answer("speed?")
```

## Patterns 2: Every match

```lua
--@name Patterns 2: Every match
-- Step 2 of 3 in examples/patterns. Shows: string.gmatch in a for loop, sets in square
-- brackets, a pattern with two captures, and string.find with a pattern and with plain text.
-- Try it: wire a Text Input into Line, e.g. "x=4, y=10, name=rex", and the outputs into
-- screens. With nothing wired it reads a sample: read the console.
-- Next: 3_templates replaces what a pattern finds.
local Line = Chip.Input("Line", PortType.String)
local Out = Chip.Outputs { Keys = PortType.String, Sum = PortType.Number, Words = PortType.Number }

local function read(line)
	local keys, sum = {}, 0
	-- Every turn of the loop gets the captures of the next match: here a name and its value.
	-- [%a_] is a set, a letter or an underscore; [^,%s] is everything but a comma or a blank.
	for key, value in string.gmatch(line, "([%a_][%w_]*)%s*=%s*([^,%s]+)") do
		keys[#keys + 1] = key
		-- Only a value that is all digits counts: an optional minus, then digits, nothing else.
		if string.match(value, "^%-?%d+$") then sum += tonumber(value) end
	end

	-- Without captures a turn gets the whole match. %a+ is a run of letters: a word.
	local words = 0
	for _ in string.gmatch(line, "%a+") do words += 1 end

	Out.Keys.Value = table.concat(keys, " ")
	Out.Sum.Value = sum
	Out.Words.Value = words
	return keys, sum, words
end
Line.Changed:Connect(read)

local keys, sum, words = read("x=4, y = 10, name=rex, offset=-3")
print(table.concat(keys, " "), sum, words)

-- find says where a match is: its first and last position. In a pattern a dot is any
-- character, so a real dot is written %. or looked for as plain text, with true as the
-- fourth argument.
print(string.find("v1.25", "%d+%.%d+"))
print(string.find("v1.25", ".", 1, true))
```

## Patterns 3: Templates

```lua
--@name Patterns 3: Templates
-- Step 3 of 3 in examples/patterns. Shows: string.gsub with its three kinds of replacement, a
-- text with %1, a table and a function, and %b for a pair of brackets.
-- Try it: wire a Text Input into Template, e.g. "Hello {name}, it is {time} (really)", a number
-- into Time, and Filled into a Text Screen. With nothing wired: read the console.
local In = Chip.Inputs { Template = PortType.String, Time = PortType.Number }
local Filled = Chip.Output("Filled", PortType.String)

local values = { name = "Rex", place = "the lab" }

local function fill(template)
	-- A table as the replacement is asked with the first capture: {name} becomes values.name.
	-- What the table lacks stays as it was.
	local text = string.gsub(template, "{(%a+)}", values)
	-- A function gets the captures and gives the replacement. nil or false keeps the match.
	-- It must not wait.
	text = string.gsub(text, "{(%a+)}", function(key)
		if key == "time" then return string.format("%.1f", In.Time.Value) end
		return nil
	end)
	-- %b() is a balanced pair of brackets with all that stands between them.
	text = string.gsub(text, "%s*%b()", "")
	return text
end

local function show()
	Filled.Value = fill(In.Template.Value)
end
In.Template.Changed:Connect(show)
In.Time.Changed:Connect(show)

print(fill("Hello {name}, welcome to {place} (a test). {unknown} stays, {time} is filled in."))
-- In a replacement text, %1 to %9 are the captures and %0 is the whole match.
print((string.gsub("2026-12-26", "(%d+)-(%d+)-(%d+)", "%3.%2.%1")))
-- gsub also says how many it replaced, and a fourth argument replaces only so many.
print(string.gsub("a b c d", "%a", "x", 2))
```
