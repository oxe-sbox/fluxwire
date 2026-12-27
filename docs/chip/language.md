# The chip language

A chip's script is Lua 5.1 with a few shortcuts from Luau.
This page lists what is there, what is not, and what differs from the Lua you may already know.

## Contents

- [In short](#in-short)
- [What comes from Lua](#what-comes-from-lua)
- [Shortcuts from Luau](#shortcuts-from-luau)
- [What is not there](#what-is-not-there)
- [Strings](#strings)
- [Patterns](#patterns)
- [Tables](#tables)
- [Classes](#classes)
- [Errors](#errors)
- [Coming from somewhere else](#coming-from-somewhere-else)

## In short

| There | Not there |
|---|---|
| Lua 5.1: locals, functions, closures, `if`, `for`, `while`, `repeat`, tables, varargs, metatables | `require`, `load`, `loadstring` |
| From Luau: `+=` and its relatives, `continue`, `//`, text in backticks, `if` as an expression, type annotations | `coroutine`. Tasks take its place: `task.spawn`, `task.wait`, `task.delay` |
| `string` with Lua patterns, plus `trim` and `split` | `os`, `io`, `debug`, `bit32` |
| `table` with `count` and `copy`, `math` with `clamp`, `round` and `lerp` | `error` with anything but a text |

The rule for every name: if it is not in the [reference](reference/README.md), it does not exist. This is not standard Lua with every library, and it is not Roblox.

## What comes from Lua

The core is Lua 5.1 as you know it:

- `local` variables, functions and closures, several results from one call.
- `if`, `elseif`, `else`, `while`, `repeat … until`, both kinds of `for`, `break`.
- Tables as lists and as dictionaries, counted from 1.
- `...` for any number of arguments.
- `and`, `or`, `not`, `==`, `~=`, `..` to join texts, `#` for a length.
- Metatables: `setmetatable`, `getmetatable`, `rawget`, `rawset`, `rawequal`, `rawlen`.
- Comments are `--` to the end of the line, and `--[[ … ]]` over several lines.

The functions written without a library before them:

| Function | What it does |
|---|---|
| `print(...)` | Writes its arguments to your console, with a tab between them |
| `type(value)` | The type of a value as text: `"nil"`, `"boolean"`, `"number"`, `"string"`, `"table"`, `"function"`, and the game's value types such as `"Vector3"` |
| `tostring(value)`, `tonumber(value, base)` | A value as text. A text as a number, or nil if it is not one |
| `pairs(t)`, `ipairs(t)`, `next(t, key)` | Loops over a table |
| `select(index, ...)`, `unpack(t, from, to)` | Work with several values at once |
| `error(message)`, `assert(value, message)`, `pcall(f, ...)` | Errors. See [Errors](#errors) |
| `Vector3(x, y, z)`, `Angles(pitch, yaw, roll)`, `Color(r, g, b, a)`, `Random(seed)` | Make a value of the game's types |

## Shortcuts from Luau

| Shortcut | Example | What it means |
|---|---|---|
| Compound assignment | `count += 1` | `count = count + 1`. There are `-=`, `*=`, `/=`, `//=`, `%=`, `^=` and `..=` too |
| `continue` | `if word == "" then continue end` | Goes on to the next round of the loop, past the rest of its body |
| Floor division | `7 // 2` | Divides and rounds down: 3 |
| Text in backticks | `` `{count} items` `` | A text that takes any expression in braces |
| `if` as an expression | `local size = if big then 10 else 5` | Gives a value. It has no `end`, and it always has an `else` |
| Type annotations | `local speed: number = 0` | Allowed. The editor warns where a value does not fit; the chip runs the same either way |

All of them in one script:

```lua
--@name Shortcuts

local Values = Chip.Input("Values", PortType.String)
local Report = Chip.Output("Report", PortType.String)

local function report(text)
	local sum, skipped = 0, 0
	for _, word in ipairs(string.split(text, " ")) do
		-- continue goes on to the next word, past the rest of the loop's body.
		if word == "" then continue end
		local number = tonumber(word)
		-- += is "sum = sum + number".
		if number then sum += number else skipped += 1 end
	end
	-- if as an expression gives a value, so it always has an else.
	local which = if skipped == 0 then "all words" else `all but {skipped}`
	-- Text in backticks takes any expression in braces. // divides and rounds down.
	Report.Value = `{sum} from {which}, half of it is {sum // 2}, the rest {sum % 2}`
end

Values.Changed:Connect(report)
report("4 8 x 15 16")
```

### Type annotations

You may write Luau's type annotations on locals, parameters and results. The editor's check warns where a value does not fit its annotation. The chip itself reads past them: a script runs the same with or without, and a warning never keeps it from running.

```lua
local function clampSpeed(speed: number, limit: number): number
	return math.clamp(speed, -limit, limit)
end

local top: number = 400
print(clampSpeed(900, top))
```

## What is not there

| Missing | What to know |
|---|---|
| `require` | A chip is one script |
| `coroutine` | Use tasks: `task.spawn` starts a run of its own, `task.wait` pauses it, `task.delay` starts it later, `task.cancel` ends it |
| `load`, `loadstring` | Not there |
| `os`, `io`, `debug` | Not there. For time, `task.wait` returns the seconds that passed, and `Chip.Every` hands them to its function |
| `bit32` | Not there |

Two more things differ from plain Lua:

- `error` takes a text only. A table or another value as the error is not possible.
- A metamethod must not wait. Only `__call` may. The function you hand to `string.gsub` must not wait either.

## Strings

Every function of the `string` library is also a method of a string, so `text:upper()` is the same as `string.upper(text)`.

| Function | What it gives |
|---|---|
| `string.len(text)`, or `#text` | The number of characters |
| `string.upper(text)`, `string.lower(text)` | The text in upper or lower case |
| `string.trim(text)` | The text without blanks at its ends |
| `string.reverse(text)` | The text backwards |
| `string.sub(text, from, to)` | The characters from … to. Negative positions count from the end: -1 is the last |
| `string.rep(text, times)` | The text repeated |
| `string.byte(text, from, to)`, `string.char(code, ...)` | Character codes of a text, and the text of character codes |
| `string.split(text, separator)` | The pieces between the separators, as a list. The separator is plain text, not a pattern |
| `string.format(pattern, ...)` | Fills a pattern: `%d` whole number, `%f` and `%.2f` decimals, `%s` text, `%x` hexadecimal, `%5d` and `%05d` width, `%%` a percent sign |
| `string.find`, `string.match`, `string.gmatch`, `string.gsub` | Work with patterns. See [Patterns](#patterns) |

```lua
local line = "  Red 12  "

-- Every string function is also a method, so calls chain left to right.
local words = line:lower():trim():split(" ")
local name, points = words[1], tonumber(words[2])

print(#name, name:upper(), name:sub(1, 2), string.rep("-", 8))
-- %-8s fills a text up to eight characters, %4d a whole number to four.
print(string.format("%-8s %4d", name, points))
print(`{name} has {points} points`)
```

A string holds at most 4,096 characters.

## Patterns

`string.find`, `string.match`, `string.gmatch` and `string.gsub` read Lua patterns. These are not regular expressions, but they do much of the same work.

| In a pattern | Matches |
|---|---|
| `%a`, `%d`, `%s`, `%w` | A letter, a digit, a blank, a letter or digit |
| `%p`, `%x` | Punctuation, a hex digit |
| `.` | Any character |
| `%A`, `%D`, `%S` … | The upper-case letter is the opposite: `%S` is no blank |
| `[a-z_]`, `[^,]` | A set, and everything but a set |
| `*`, `+`, `-`, `?` after a character | Any number of it, one or more, as few as possible, one or none |
| `^` at the start, `$` at the end | Bind the match to the ends of the text |
| `( )` | Captures what stands between. `()` captures a position, `%1` is the first capture again |
| `%bxy` | A balanced pair, such as `%b()` |
| `%f[set]` | A border |
| `%` before any other character | Takes it as itself: `%.` is a dot, `%?` a question mark |

| Function | What it gives |
|---|---|
| `string.find(text, pattern, start, plain)` | Where the pattern first matches: its first and last position, then its captures. nil for no match. With `plain` as true the pattern is looked for as it stands |
| `string.match(text, pattern, start)` | What the pattern first matches: its captures, or the whole match if it has none. nil for no match |
| `string.gmatch(text, pattern)` | For a loop over every match: each turn gets the captures, or the whole match |
| `string.gsub(text, pattern, replacement, most)` | The text with every match replaced, and how many were. `most` replaces only so many |

A script that reads a typed command:

```lua
--@name Read a command

local Command = Chip.Input("Command", PortType.String)
local Out = Chip.Outputs { Answer = PortType.String, Speed = PortType.Number }

local speed = 0

local function read(text)
	-- ^ and $ bind the pattern to the whole text. %s* is any number of blanks, %s+ at
	-- least one, %d+ one or more digits. The brackets capture what stands between them.
	local value = string.match(text, "^%s*speed%s+(%d+)%s*$")
	if value then
		-- A capture is always text: tonumber turns "40" into 40.
		speed = tonumber(value)
		return `speed is now {speed}`
	end

	-- A % before a character takes it as itself, so %? is a question mark.
	if string.match(text, "^%s*speed%?%s*$") then return `speed is {speed}` end
	return `not understood: {text}`
end

Command.Changed:Connect(function(text)
	Out.Answer.Value = read(text)
	Out.Speed.Value = speed
end)
```

Every match, and replacing:

```lua
local line = "x=4, y = 10, mode=fast"

-- Every turn of the loop gets the captures of the next match.
for key, value in string.gmatch(line, "([%a_][%w_]*)%s*=%s*([^,%s]+)") do
	print(key, value)
end

-- In a replacement text, %1 to %9 are the captures and %0 is the whole match.
print((string.gsub("2026-12-26", "(%d+)-(%d+)-(%d+)", "%3.%2.%1")))

-- A table as the replacement is asked with the first capture. What it lacks stays as it was.
local values = { item = "the key", place = "the lab" }
print((string.gsub("Take {item} to {place}", "{(%a+)}", values)))

-- A dot is any character in a pattern. With true as the fourth argument, find looks for plain text.
print(string.find("v1.25", "%d+%.%d+"))
print(string.find("v1.25", ".", 1, true))
```

The replacement of `string.gsub` is one of three things:

| Replacement | How it is used |
|---|---|
| A text | `%1` to `%9` stand for the captures, `%0` for the whole match |
| A table | Asked with the first capture. nil or false leaves the match as it is |
| A function | Gets the captures and gives the replacement. nil or false leaves the match as it is. It must not wait |

## Tables

A table is a list, a dictionary, or both.

```lua
--@name Ranking

local Line = Chip.Input("Line", PortType.String)
local Top = Chip.Output("Top", PortType.String)
local Names = Chip.Output("Names", PortType.Number)

-- A table as a dictionary: a name is the key, its points the value.
local points = {}

local function show()
	-- pairs visits every key, in no promised order. So the entries go into a list first.
	local ranking = {}
	for name, score in pairs(points) do
		table.insert(ranking, { name = name, score = score })
	end
	-- A list can be sorted by a rule: more points first, equal points by name.
	table.sort(ranking, function(a, b)
		if a.score ~= b.score then return a.score > b.score end
		return a.name < b.name
	end)

	local rows = {}
	-- ipairs walks a list from 1 upward, in order.
	for place, entry in ipairs(ranking) do
		rows[place] = `{place}. {entry.name} {entry.score}`
	end
	Top.Value = table.concat(rows, "\n")
	-- # counts a list only and would say 0 here; table.count counts every key.
	Names.Value = table.count(points)
end

Line.Changed:Connect(function(line)
	local words = line:lower():trim():split(" ")
	local score = tonumber(words[2])
	if not score then return end
	-- A key that was never set reads as nil: "or 0" makes that a first score.
	points[words[1]] = (points[words[1]] or 0) + score
	show()
end)
```

| Function | What it does |
|---|---|
| `table.insert(t, value)`, `table.insert(t, position, value)` | Adds a value at the end, or at a position, moving the rest up |
| `table.remove(t, position)` | Takes out and returns the last value, or the one at a position |
| `table.sort(t, before)` | Sorts a list by `<`, or by a function that says whether `a` belongs before `b` |
| `table.concat(t, separator)` | The texts and numbers of a list joined into one text |
| `table.count(t)` | How many keys hold a value: all of them, not only 1 to `#t` |
| `table.copy(t)` | A new table with the same keys and values. Tables inside are shared, not copied |
| `table.unpack(t, from, to)`, or `unpack` | The values of a list as single results: `local a, b = unpack(pair)` |

A function with `...` takes any number of values:

```lua
local function join(...)
	local parts = {}
	-- select("#", ...) counts the values, nils included; select(i, ...) gives them from i on.
	for i = 1, select("#", ...) do
		local value = select(i, ...)
		parts[i] = tostring(value)
	end
	return table.concat(parts, " ")
end

print(join("the best", 3, "are", true))
```

> [!NOTE]
> A table made anew in every round of a fast loop counts against the chip's memory. Make it once and write over it.

## Classes

There is no `class` keyword. A class is a plain table of methods, and `setmetatable` with `__index` makes objects of it.

```lua
--@name Counters

local In = Chip.Inputs { Left = PortType.Trigger, Right = PortType.Trigger }
local Out = Chip.Outputs { LeftCount = PortType.Number, RightCount = PortType.Number }

-- The class is a plain table. Its functions are the methods.
local Counter = {}
-- An object that lacks a key asks the __index of its metatable: here, the class itself.
Counter.__index = Counter

-- By custom the function that makes an object is called new.
function Counter.new(output, step)
	-- The object holds its own data. setmetatable gives it the class and returns it.
	return setmetatable({ count = 0, step = step or 1, output = output }, Counter)
end

-- A function written with : gets the object as self.
function Counter:press()
	self.count += self.step
	self.output.Value = self.count
	return self.count
end

local left, right = Counter.new(Out.LeftCount), Counter.new(Out.RightCount, 10)
In.Left.Changed:Connect(function() left:press() end)
In.Right.Changed:Connect(function() right:press() end)
```

### One class on another

```lua
local Shape = {}
Shape.__index = Shape
-- tostring and print ask __tostring.
Shape.__tostring = function(self) return self:describe() end

function Shape.new(name)
	return setmetatable({ name = name }, Shape)
end
function Shape:area() return 0 end
function Shape:describe()
	return `{self.name} with an area of {math.round(self:area())}`
end

-- The child class: what it lacks, it asks Shape for.
local Rectangle = setmetatable({}, { __index = Shape })
Rectangle.__index = Rectangle
-- A metamethod is looked for in the object's own metatable only, so each class sets it.
Rectangle.__tostring = Shape.__tostring

function Rectangle.new(width, height)
	-- Made by the parent, then turned into a Rectangle.
	local rectangle = Shape.new("rectangle")
	rectangle.width, rectangle.height = width, height
	return setmetatable(rectangle, Rectangle)
end
-- Replaces Shape's area. describe is still Shape's, and calls this one.
function Rectangle:area() return self.width * self.height end

print(Shape.new("shape"))
print(Rectangle.new(3, 4))
```

### Metamethods

The fields of a metatable say what a table does where a plain one stops.

| Field | Asked for |
|---|---|
| `__index` | A key the table lacks. A table to look in, or a function that gets the table and the key |
| `__newindex` | Writing a key the table lacks |
| `__call` | Calling the table like a function |
| `__tostring` | `tostring` and `print` |
| `__eq` | `==` between two tables that are not the same one. `~=` is its opposite |
| `__lt`, `__le` | `<` and `<=`. `>` and `>=` are the same two with the sides swapped |
| `__len`, `__concat`, `__unm` | `#`, `..` and the minus before a value |
| `__add`, `__sub`, `__mul`, `__div`, `__mod`, `__pow`, `__idiv` | `+`, `-`, `*`, `/`, `%`, `^` and `//` |

A metatable with a field `__metatable` shows that field to `getmetatable` and cannot be changed any more.

```lua
local Money = {}
Money.__index = Money

local function money(cents)
	return setmetatable({ cents = cents }, Money)
end

Money.__add = function(a, b) return money(a.cents + b.cents) end
Money.__eq = function(a, b) return a.cents == b.cents end
Money.__lt = function(a, b) return a.cents < b.cents end
Money.__tostring = function(a) return string.format("%d.%02d", a.cents // 100, a.cents % 100) end

local price, tip = money(1250), money(200)
print(price + tip, price == money(1250), tip < price)
```

> [!WARNING]
> A metamethod must not wait: it stands where an operator stands. Only `__call` may call `task.wait`.

## Errors

| Call | What it does |
|---|---|
| `error(message)` | Stops the chip with the message as its error, unless a `pcall` further up catches it. The message is a text |
| `assert(value, message)` | Stops with the message when the value is false or nil. Otherwise gives all its arguments back |
| `pcall(f, ...)` | Calls `f` and catches errors: returns true and `f`'s results, or false and the error |

```lua
local function half(value)
	assert(type(value) == "number", "half needs a number")
	return value / 2
end

local ok, result = pcall(half, "ten")
print(ok, result)
```

Two things `pcall` does not do:

- It does not catch running out of steps or memory. A chip over its budget stops. See [the step budget](README.md#errors-the-step-budget-and-limits).
- It is not needed for a refusal by the server. A call that reaches into the world answers nil or false and a `Failure` instead of throwing. See [what the host allows](README.md#what-the-host-allows).

## Coming from somewhere else

### From plain Lua

| You expect | In a chip |
|---|---|
| `require`, `load`, `loadstring` | Not there. A chip is one script |
| `coroutine.create`, `coroutine.yield` | Not there. `task.spawn`, `task.wait`, `task.delay` and `task.cancel` take their place |
| `os`, `io`, `debug` | Not there |
| `error({ code = 1 })` | `error` takes a text only |
| `type` gives one of Lua's eight names | `type` also names the game's values: `"Vector3"`, `"Color"`, `"Player"` |
| `math.randomseed` | Not there. `Random(seed)` gives a generator that draws the same numbers for the same seed. `math.random` stays for numbers that need no seed |
| Every function of the standard libraries | Only the ones in the reference. In return there are `string.trim`, `string.split`, `table.count`, `table.copy`, `math.clamp`, `math.round` and `math.lerp` |
| A loop may run as long as it likes | A chip has a step budget. A loop without a wait stops the chip |
| `print` writes to a terminal | `print` writes to the chip owner's console in the editor |

### From Luau on Roblox

The shortcuts are the same, and events look familiar: `event:Connect(f)` gives a connection with `Disconnect()`. The rest is not Roblox.

| You expect | In a chip |
|---|---|
| `Vector3.new(x, y, z)` and `v.X` | `Vector3(x, y, z)` and `v.x`. The same for `Angles(pitch, yaw, roll)` and `Color(r, g, b)` |
| `Color3.fromRGB(255, 128, 0)` | `Color.FromBytes(255, 128, 0)`. `Color(r, g, b)` takes parts from 0 to 1 |
| `typeof(value)` | `type(value)` names the game's values too |
| `signal:Wait()` | An event has `Connect` and `Once`, and nothing else |
| `task.defer` and the rest of `task` | `task` has `wait`, `spawn`, `delay` and `cancel` |
| `table.find`, `table.clone`, `table.freeze` | Not there. `table.copy` makes a copy |
| `coroutine`, `os`, `bit32`, `buffer`, `utf8` | Not there |
| Type annotations are checked | The editor warns, the chip ignores them |
| `game`, `workspace`, instances | The world comes as handles from `Entities` and `Players` |

### From Starfall

| You expect | In a chip |
|---|---|
| `--@client`, `--@shared`, `--@include` | An error. The directives are `--@name`, `--@author`, `--@version` and `--@server`. Every chip runs on the server, and a chip is one script |
| `hook.add("tick", name, f)` | Events are values with `Connect`: `Chip.Tick:Connect(f)`, `Players.Died:Connect(f)` |
| `timer.create`, `timer.simple` | `Chip.Every(seconds, f)`, `task.delay(seconds, f)`, or a loop with `task.wait` |
| `wire.adjustPorts` and `wire.ports` | `Chip.Input` and `Chip.Output` at the top level of the script, with name and type written out |
| A render hook that draws every frame on each player's machine | The chip draws a picture on the server with `Render`, and `screen:Show(Render.Frame())` sends it. What should move is a `Render.Live` value |
| A quota of processor time | A budget of steps: a statement is a step, a call three more |
| An error when something is not permitted | nil or false, and a `Failure` that says why |
| `Vector(x, y, z)`, `Angle(p, y, r)` | `Vector3(x, y, z)`, `Angles(pitch, yaw, roll)` |
| `Color(255, 128, 0)` | `Color.FromBytes(255, 128, 0)`. `Color(r, g, b)` takes parts from 0 to 1 |

### From Expression 2

| You expect | In a chip |
|---|---|
| `@inputs A B` and `@outputs Out` | `Chip.Input("A", PortType.Number)` and `Chip.Output("Out", PortType.Number)` |
| The code runs again on every input change | The script runs once, top to bottom. Connect a function to an input's `Changed` for what should happen on a change |
| `@persist` | A local variable at the top of the script keeps its value for as long as the chip lives |
| `first()` | The top of the script is the first run |
| `interval(100)`, `runOnTick(1)` | `Chip.Every(0.1, f)`, a loop with `task.wait`, or `Chip.Tick:Connect(f)` |
| `entity():pos()` | `Entities.Self().Position`. What a thing has is read as a field |
| `owner()` | `Players.Owner()` |

## See also

- [The Chip](README.md): placing a chip, the editor, ports, events and the world.
- [Cookbook](cookbook.md): short scripts to copy and change.
- [Reference](reference/README.md): every name a script can use.
