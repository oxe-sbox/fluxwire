# Examples: players

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/players`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Players 1: Who's here

```lua
--@name Players 1: Who's here
-- Step 1 of 3 in examples/players. Shows: the players of the server and the chip's owner, as handles.
-- Try it: wire Names into a Text Screen's Text. Count is how many play, Owner whose chip this is,
-- and Where names the server, its map and how full it is.
-- A server can switch Players off for chips: the list is then refused, and the console says why.
-- Next: 2_keys adds the keys the owner holds.
local Count = Chip.Output("Count", PortType.Number)
local Names = Chip.Output("Names", PortType.String)
local Owner = Chip.Output("Owner", PortType.String)
local Where = Chip.Output("Where", PortType.String)

-- Asking for everyone costs steps for every player: a list of names is new often enough like this.
local EVERY = 2

while true do
	-- A refused call gives nil and the reason, here Failure.NotAllowed.
	local players, why = Players.All()
	if not players then
		print("no players:", why)
		return
	end
	local names = {}
	for _, player in ipairs(players) do
		-- A handle is read like a table: Name, Health, Position and more.
		table.insert(names, `{player.Name} ({math.round(player.Health)})`)
	end
	Count.Value = #players
	Names.Value = table.concat(names, "\n")
	-- Owner() is nil while the owner is not in the game.
	local owner = Players.Owner()
	Owner.Value = owner and owner.Name or ""
	-- The Server library has a switch of its own: Chip.Allows asks before the chip reads it.
	if Chip.Allows(Library.Server) then
		Where.Value = `{Server.Name} on {Server.Map}, {Server.PlayerCount} of {Server.MaxPlayers}`
	end
	task.wait(EVERY)
end
```

## Players 2: Keys

```lua
--@name Players 2: Keys
-- Step 2 of 3 in examples/players. Shows: the keys of the chip's owner, wherever they stand: no seat
-- and no wire.
-- Try it: walk, run, duck and jump. Move is the direction keys as a vector (x forward, y left), Held
-- names what is held, Sprint is on while run is held with a direction, Jump pulses on every jump.
-- A server can switch Input off for chips: the events then stay silent, and Allowed is false.
-- Next: 3_scoreboard adds every player's numbers, sorted into a table.
local Out = Chip.Outputs {
	Move = PortType.Vector3, Held = PortType.String, Sprint = PortType.Boolean,
	Jump = PortType.Trigger, Allowed = PortType.Boolean,
}

-- The actions this chip follows, in the order Held names them.
local FOLLOWED = {
	InputAction.Forward, InputAction.Backward, InputAction.Left, InputAction.Right,
	InputAction.Run, InputAction.Duck,
}

-- What is held, by the action's name: the events keep it current, so nothing asks in a loop.
local held = {}

local function axis(positive, negative)
	return (held[positive] and 1 or 0) - (held[negative] and 1 or 0)
end

local function update()
	local x, y = axis("Forward", "Backward"), axis("Left", "Right")
	Out.Move.Value = Vector3(x, y, 0)
	Out.Sprint.Value = held.Run == true and (x ~= 0 or y ~= 0)
	local names = ""
	for _, action in ipairs(FOLLOWED) do
		if held[action.Name] then names ..= action.Name .. " " end
	end
	Out.Held.Value = names:trim()
end

-- Both events hand over the action, an InputAction member: compare it, or read its Name.
Input.KeyPressed:Connect(function(action)
	if action == InputAction.Jump then Out.Jump:Pulse() end
	held[action.Name] = true
	update()
end)

Input.KeyReleased:Connect(function(action)
	held[action.Name] = nil
	update()
end)

-- A key already held when the chip starts tells no event: IsDown asks about right now.
for _, action in ipairs(FOLLOWED) do
	if Input.IsDown(action) then held[action.Name] = true end
end
Out.Allowed.Value = Chip.Allows(Library.Input)
update()
```

## Players 3: Scoreboard

```lua
--@name Players 3: Scoreboard
-- Step 3 of 3 in examples/players. Shows: every player's kills, deaths and ping, sorted and set into
-- the columns of a grid of characters.
-- Try it: wire Board into a Text Screen's Text and give that screen the Mono font, so the columns
-- stand in line. The best is at the top, the chip's owner is marked with >. A text wired into
-- Search lists only the players whose name holds it. Leader names the first, Listed counts the rows.
-- A server can switch Players off for chips: the board then says why it stays empty.
local Search = Chip.Input("Search", PortType.String)
local Board = Chip.Output("Board", PortType.String)
local Leader = Chip.Output("Leader", PortType.String)
local Listed = Chip.Output("Listed", PortType.Number)

local ROWS, NAME_WIDTH = 10, 16
local REFRESH = 2
-- A mark, a rank, a name and three numbers: the widths below add up to this.
local WIDTH = 2 + 3 + NAME_WIDTH + 4 + 4 + 5
local HEAD_ROWS = 2

local board = Grid.Create(WIDTH, HEAD_ROWS + ROWS + 1)

-- %-16s pads on the right, %3s on the left: every column keeps its width. The pattern is text
-- in backticks, so the name's width comes from the constant.
local function line(rank, name, kills, deaths, ping)
	return string.format(`%2s %-{NAME_WIDTH}s %3s %3s %4s`, rank, name:sub(1, NAME_WIDTH), kills, deaths, ping)
end

-- Kills first, then the fewer deaths, then the name: a sort needs an order with no ties left.
local function better(a, b)
	if a.kills ~= b.kills then return a.kills > b.kills end
	if a.deaths ~= b.deaths then return a.deaths < b.deaths end
	return a.name < b.name
end

-- Each handle is read once, into a plain table: the sort then compares numbers and costs little.
local function read(players)
	local owner = Players.Owner()
	local rows = {}
	for _, player in ipairs(players) do
		table.insert(rows, {
			name = player.Name, kills = player.Kills, deaths = player.Deaths,
			ping = math.round(player.Ping), own = player == owner,
		})
	end
	table.sort(rows, better)
	return rows
end

local function refused(why)
	board:Fill()
	board:SetRow(1, `no players: {why}`)
	Board.Value = board.Text
	Leader.Value = ""
	Listed.Value = 0
end

local function refresh()
	-- Find gives the players whose name holds the text; All gives everyone.
	local search = Search.Value
	local players, why
	if search ~= "" then players, why = Players.Find(search) else players, why = Players.All() end
	if not players then return refused(why) end

	local rows = read(players)
	board:Fill()
	board:SetRow(1, "  " .. line("#", "PLAYER", "K", "D", "PING"))
	board:SetRow(2, string.rep("-", WIDTH))
	for rank = 1, math.min(#rows, ROWS) do
		local row = rows[rank]
		local y = HEAD_ROWS + rank
		-- Set writes from a column on and leaves the rest of the row as it is.
		board:Set(3, y, line(rank, row.name, row.kills, row.deaths, row.ping))
		if row.own then board:Set(1, y, ">") end
	end
	local more = #rows - ROWS
	local foot = if search ~= "" then `{#rows} named "{search}"` else `{#rows} playing`
	board:SetRow(HEAD_ROWS + ROWS + 1, if more > 0 then `{foot}, {more} more` else foot)

	Board.Value = board.Text
	Leader.Value = rows[1] and rows[1].name or ""
	Listed.Value = math.min(#rows, ROWS)
end

-- A kill or a death changes the order: show it at once and not at the next round.
Players.Killed:Connect(refresh)
Players.Died:Connect(refresh)
Search.Changed:Connect(refresh)

-- Pings drift and players come and go: once every few seconds is enough for that.
while true do
	refresh()
	task.wait(REFRESH)
end
```
