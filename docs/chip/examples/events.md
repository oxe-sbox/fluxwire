# Examples: events

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/events`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Events 1: Use me

```lua
--@name Events 1: Use me
-- Step 1 of 3 in examples/events. Shows: connecting a function to an event, for once or for good,
-- and ending the connection.
-- Try it: look at the chip and press the use key. Presses counts, the first press is also greeted
-- in the console, and after ten presses the chip stops listening.
-- Next: 2_chat_commands adds an event that hands values over, and a library a server can switch off.
local Presses = Chip.Output("Presses", PortType.Number)
local Listening = Chip.Output("Listening", PortType.Boolean)

local LIMIT = 10
local presses = 0

-- Once runs its function the next time only, then lets go by itself.
Chip.Used:Once(function()
	print("the first press")
end)

-- Connect gives a connection back: keep it to stop listening later.
local used
used = Chip.Used:Connect(function()
	presses += 1
	Presses.Value = presses
	if presses < LIMIT then return end
	-- With no function left on Chip.Used the chip no longer takes the use key.
	used:Disconnect()
	Listening.Value = used.Connected
end)
Listening.Value = used.Connected
```

## Events 2: Chat commands

```lua
--@name Events 2: Chat commands
-- Step 2 of 3 in examples/events. Shows: an event that hands values over, and answering in the chat.
-- Try it: write "!door open", "!door close", "!light 75" or "!help" in the chat. Only the chip's
-- owner is obeyed: Door and Light follow, and the chip answers its owner alone.
-- A server can switch Chat and Players off for chips: the chip then obeys nobody, and Allowed is false.
-- Next: 3_kill_feed adds many events that write one list.
local Door = Chip.Output("Door", PortType.Boolean)
local Light = Chip.Output("Light", PortType.Number)
local Allowed = Chip.Output("Allowed", PortType.Boolean)

local PREFIX = "!"
local HELP = "door open | door close | light <0 to 100>"

-- Chat.Tell is refused when lines come too fast, two a second: the console says why.
local function tell(text)
	local ok, why = Chat.Tell(text)
	if not ok then print("not told:", why) end
end

-- A command is a name and a function that gets the word after it.
local commands = {}

function commands.door(word)
	if word ~= "open" and word ~= "close" then return tell(HELP) end
	Door.Value = word == "open"
	tell(word == "open" and "door opened" or "door closed")
end

function commands.light(word)
	-- tonumber gives nil for what is no number: a typing mistake must not stop the chip.
	local percent = tonumber(word)
	if not percent then return tell(HELP) end
	percent = math.clamp(percent, 0, 100)
	Light.Value = percent / 100
	tell(`light at {percent} %`)
end

function commands.help()
	tell(HELP)
end

Chat.Said:Connect(function(player, text)
	-- Everyone's lines arrive here. Two handles of the same player are equal; without an owner
	-- to compare with, nil would equal a nil player, so that is asked first.
	local owner = Players.Owner()
	if not owner or player ~= owner then return end
	if text:sub(1, #PREFIX) ~= PREFIX then return end

	local words = string.split(text:sub(#PREFIX + 1):lower(), " ")
	local command = commands[words[1]]
	if not command then return tell(`no command "{words[1]}", try {PREFIX}help`) end
	command(words[2])
end)

Allowed.Value = Chip.Allows(Library.Chat) and Chip.Allows(Library.Players)
```

## Events 3: Kill feed

```lua
--@name Events 3: Kill feed
-- Step 3 of 3 in examples/events. Shows: many events of two libraries writing one list, what a
-- Damage value tells about a hit, connections kept to switch a part of the feed off, and a last word.
-- Try it: wire Feed into a Text Screen's Text. Who joins, spawns, is hit, dies or kills appears as a
-- line, the newest at the bottom. Kills counts, Top names who killed most while the chip watched.
-- While Quiet is true the hits are left out; a pulse on Clear empties the list.
-- A server can switch Players and Entities off for chips, each on its own: their events then stay
-- silent, and the feed says so once.
local Quiet = Chip.Input("Quiet", PortType.Boolean)
local Clear = Chip.Input("Clear", PortType.Trigger)
local Feed = Chip.Output("Feed", PortType.String)
local Kills = Chip.Output("Kills", PortType.Number)
local Top = Chip.Output("Top", PortType.String)

local LINES = 8
-- A scratch is no news: hits below this are left out.
local MIN_DAMAGE = 10
-- The kinds of hit worth a word, asked in this order: a shot to the head is a bullet too.
local KINDS = {
	{ DamageTag.Headshot, "headshot" },
	{ DamageTag.Explosion, "blast" },
	{ DamageTag.Fall, "fall" },
	{ DamageTag.Melee, "melee" },
	{ DamageTag.Bullet, "bullet" },
}

local lines, kills, byPlayer = {}, 0, {}

local function add(text)
	table.insert(lines, text)
	if #lines > LINES then table.remove(lines, 1) end
	Feed.Value = table.concat(lines, "\n")
end

-- An attacker is nil when nobody did it, or when the chip may not see who did.
local function nameOf(entity)
	return entity and entity.Name or "the world"
end

local function kindOf(damage)
	for _, kind in ipairs(KINDS) do
		if damage:HasTag(kind[1]) then return kind[2] end
	end
	return "hit"
end

-- Players.Hurt and Entities.Hurt hand over the same two values, so one function serves both.
local function hurt(victim, damage)
	if damage.Damage < MIN_DAMAGE then return end
	local with = damage.Weapon and ` with {damage.Weapon.Name}` or ""
	add(`{nameOf(damage.Attacker)} > {victim.Name}: {math.round(damage.Damage)} {kindOf(damage)}{with}`)
end

-- The two connections of the hits, kept so that Quiet can end them and make them again.
local hits = {}
local function listenToHits()
	for _, connection in ipairs(hits) do connection:Disconnect() end
	hits = {}
	if Quiet.Value then return end
	hits = { Players.Hurt:Connect(hurt), Entities.Hurt:Connect(hurt) }
end
Quiet.Changed:Connect(listenToHits)
listenToHits()

Clear.Changed:Connect(function()
	lines = {}
	Feed.Value = ""
end)

-- Joined and Left come with a name and a Steam id: there is no player in the world yet, or no more.
Players.Joined:Connect(function(name) add(`+ {name} joined`) end)
Players.Left:Connect(function(name) add(`- {name} left`) end)
Players.Spawned:Connect(function(player) add(`{player.Name} spawned`) end)

-- A player killed by a player tells both Died and Killed: Died keeps the deaths no player caused.
Players.Died:Connect(function(player, attacker)
	if attacker and attacker:IsA(EntityType.Player) then return end
	add(`x {player.Name} died by {nameOf(attacker)}`)
end)

Players.Killed:Connect(function(player, victim)
	kills += 1
	Kills.Value = kills
	-- A table takes any text as a key: the Steam id stays the same when a player rejoins.
	local count = (byPlayer[player.SteamId] or 0) + 1
	byPlayer[player.SteamId] = count
	add(`x {player.Name} killed {victim.Name} ({count})`)

	local best = 0
	for _, other in ipairs(Players.All()) do
		local theirs = byPlayer[other.SteamId] or 0
		if theirs > best then best, Top.Value = theirs, other.Name end
	end
end)

-- Removed is a short last run, up to its first wait: enough for a word in the console.
Chip.Removed:Connect(function()
	print(`the feed saw {kills} kills`)
end)

if not Chip.Allows(Library.Players) then add("Players is switched off for chips here") end
if not Chip.Allows(Library.Entities) then add("Entities is switched off for chips here") end
```
