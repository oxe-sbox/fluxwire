# Examples: language

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/language`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Language 1: Shortcuts

```lua
--@name Language 1: Shortcuts
-- Step 1 of 3 in examples/language. Shows: +=, continue, //, `text {value}` and if as an expression.
-- Try it: wire a Text Input into Values and Report into a Text Screen, then type numbers with
-- blanks between them: "4 8 x 15". With nothing wired it runs once on a sample: read the console.
-- Next: 2_tables_and_strings takes text apart and keeps what it finds in tables.
local Values = Chip.Input("Values", PortType.String)
local Report = Chip.Output("Report", PortType.String)

local function report(text)
	local sum, skipped = 0, 0
	for _, word in ipairs(string.split(text, " ")) do
		-- continue goes on to the next word, past the rest of the loop's body.
		if word == "" then continue end
		local number = tonumber(word)
		-- += is "sum = sum + number". There are -=, *= and /= too.
		if number then sum += number else skipped += 1 end
	end
	-- if as an expression gives a value, so it always has an else.
	local which = if skipped == 0 then "all words" else `all but {skipped}`
	-- Text in backticks takes any expression in braces. // divides and rounds down.
	Report.Value = `{sum} from {which}, half of it is {sum // 2}, the rest {sum % 2}`
	print(Report.Value)
end
Values.Changed:Connect(report)
report("4 8 x 15 16")
```

## Language 2: Tables and strings

```lua
--@name Language 2: Tables and strings
-- Step 2 of 3 in examples/language. Shows: a table as a dictionary and as a list, sorting by a
-- rule, and the string functions that take text apart and put it together.
-- Try it: wire a Text Input into Line and Top into a Text Screen. "anna 12" gives anna twelve
-- points, "anna 5" five more, "reset" clears; Top lists the best three and Names counts
-- everyone. With nothing wired it runs on a sample and prints the list.
-- Next: 3_budget_and_errors is about what happens when code runs long or goes wrong.
local Line = Chip.Input("Line", PortType.String)
local Top = Chip.Output("Top", PortType.String)
local Names = Chip.Output("Names", PortType.Number)

local SHOWN, NAME_LENGTH = 3, 8

-- A table as a dictionary: a name is the key, its points the value.
local points = {}
local function show()
	-- pairs visits every key, in no promised order. So the entries go into a list first...
	local ranking = {}
	for name, score in pairs(points) do
		table.insert(ranking, { name = name, score = score })
	end
	-- ...and a list can be sorted, here by a rule: more points first, equal points by name.
	-- table.remove without a position then takes the last item until three are left.
	table.sort(ranking, function(a, b)
		if a.score ~= b.score then return a.score > b.score end
		return a.name < b.name
	end)
	while #ranking > SHOWN do table.remove(ranking) end

	local rows = {}
	-- ipairs walks a list from 1 upward, in order.
	for place, entry in ipairs(ranking) do
		-- %-8s fills a text up to eight characters, %4d a whole number to four.
		rows[place] = string.format("%d. %-8s %4d", place, entry.name:upper(), entry.score)
	end
	Top.Value = table.concat(rows, "\n")
	-- # counts a list only and would say 0 here; table.count counts every key.
	Names.Value = table.count(points)
end

local function take(line)
	-- Every string function is also a method of a string, so calls chain left to right.
	local words = line:lower():trim():split(" ")
	if words[1] == "reset" then
		points = {}
	elseif #words == 2 and tonumber(words[2]) then
		local name = words[1]:sub(1, NAME_LENGTH)
		-- A key that was never set reads as nil: "or 0" makes that a first score.
		points[name] = (points[name] or 0) + tonumber(words[2])
	else
		print(`not understood: "{line}"`)
	end
	show()
end

-- A function with ... takes any number of values. select("#", ...) counts them, nils included,
-- and select(i, ...) gives the values from position i on: the first of them lands in value.
local function join(...)
	local parts = {}
	for i = 1, select("#", ...) do
		local value = select(i, ...)
		parts[i] = tostring(value)
	end
	return table.concat(parts, " ")
end

Line.Changed:Connect(take)
for _, line in ipairs({ "anna 12", "Ben 30", "cleo 7", "anna 25", "dora 7", "what?" }) do
	take(line)
end
print(join(Names.Value, "names, the best", SHOWN, "are:"))
print(Top.Value)
```

## Language 3: Budget and errors

```lua
--@name Language 3: Budget and errors
-- Step 3 of 3 in examples/language. Shows: the three ways a chip's code can come to a halt,
-- and what to do about each: the step budget, an error, and a refusal.
-- Try it: wire a number into Limit and a Button into Run. Primes counts the primes up to
-- Limit while Busy is true; Problem says why a Limit was not taken (try -5 or 99999). The
-- console tells the rest.
local In = Chip.Inputs { Limit = PortType.Number, Run = PortType.Trigger }
local Out = Chip.Outputs { Primes = PortType.Number, Busy = PortType.Boolean, Problem = PortType.String }

local MAX_LIMIT = 2000
-- How many divisions the chip tries before it rests for a tick.
local WORK_A_TICK = 20

-- 1. The budget. Every statement costs a step, a call a few more, and a chip may spend a few
-- hundred a tick. Over that the server stops it, and no pcall catches that. So code that runs
-- long counts its work and rests on the way: task.wait() without a time waits one tick.
local function countPrimes(limit)
	local found, work = 0, 0
	for n = 2, limit do
		local isPrime = true
		for divisor = 2, math.floor(math.sqrt(n)) do
			work += 1
			if work >= WORK_A_TICK then
				work = 0
				-- The count so far, so that it is seen growing while the chip works.
				Out.Primes.Value = found
				task.wait()
			end
			if n % divisor == 0 then
				isPrime = false
				break
			end
		end
		if isPrime then found += 1 end
	end
	return found
end

-- 2. An error. error() stops the whole chip with its message, unless a pcall further up the
-- calls catches it: then pcall gives false and the message instead of true and the results.
local function checked(limit)
	if limit < 2 then error(`Limit must be 2 or more, not {limit}`) end
	if limit > MAX_LIMIT then error(`Limit must be {MAX_LIMIT} or less, not {limit}`) end
	return math.floor(limit)
end

-- 3. A refusal. A call that reaches into the world does not throw when it cannot do its work:
-- it answers nil or false, and then a member of the enum Failure that says why. Here the chip
-- asks for an input it does not have.
local function showRefusal()
	local ok, why = Entities.Self():SetInput("Speed", 1)
	if ok then return end
	-- A Failure compares with ==, and its Name is its text.
	print(`SetInput was refused: {why.Name}`, why == Failure.NoInput)
end

local isRunning = false

In.Run.Changed:Connect(function()
	-- A handler that waits is still under way when the next pulse arrives.
	if isRunning then return end

	local ok, result = pcall(checked, In.Limit.Value)
	if not ok then
		Out.Problem.Value = tostring(result)
		print("not started:", result)
		return
	end

	isRunning = true
	Out.Problem.Value, Out.Busy.Value = "", true
	local found = countPrimes(result)
	Out.Primes.Value, Out.Busy.Value = found, false
	isRunning = false
	print(`{found} primes up to {result}`)
end)

showRefusal()
```
