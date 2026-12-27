# Examples: loadout

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/loadout`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Loadout 1: Pockets

```lua
--@name Loadout 1: Pockets
-- Step 1 of 3 in examples/loadout. Shows: what a player carries: the weapons, the one in hand,
-- armor, and whether they are an admin.
-- Try it: wire Text into a Text Screen and pick up or switch weapons. Held is the weapon in
-- your hands, Carried how many you have, Armor what is left of it.
-- A server can switch Players off for chips: then there is no owner to read.
-- Next: 2_quick_draw has the chip choose the weapon.
local Out = Chip.Outputs {
	Held = PortType.String, Carried = PortType.Number, Armor = PortType.Number,
	Admin = PortType.Boolean, Text = PortType.String,
}

local EVERY = 0.5

while true do
	-- Owner() is nil while the owner is not in the game, or when Players is switched off.
	local owner = Players.Owner()
	if owner then
		-- Weapons are names as the game's files have them ("physgun", "usp"), in the order of
		-- their slots; Weapon is the one in hand, nil with empty hands.
		local weapons = owner.Weapons or {}
		local held = owner.Weapon or ""
		local rows = {}
		for slot, name in ipairs(weapons) do
			rows[slot] = (if name == held then "> " else "  ") .. name
		end
		Out.Held.Value, Out.Carried.Value = held, #weapons
		Out.Armor.Value, Out.Admin.Value = math.round(owner.Armor or 0), owner.IsAdmin
		Out.Text.Value = table.concat(rows, "\n")
	else
		Out.Text.Value = "no owner in the game"
	end
	task.wait(EVERY)
end
```

## Loadout 2: Quick draw

```lua
--@name Loadout 2: Quick draw
-- Step 2 of 3 in examples/loadout. Shows: the chip choosing the weapon a player holds, and a
-- refusal told apart by its reason.
-- Try it: carry two or more weapons and pulse Next: you take out the one after the one in your
-- hands. Put a text such as usp on Name and pulse Draw to take out that one. Held is what you
-- hold now, Status what happened.
-- Choosing a weapon for a player needs PlayerControl, which a server leaves to admins at first.
-- Next: 3_armory hands out armor and a weapon to whoever uses the chip.
local In = Chip.Inputs { Next = PortType.Trigger, Draw = PortType.Trigger, Name = PortType.String }
local Out = Chip.Outputs { Held = PortType.String, Status = PortType.String }

local function draw(owner, name)
	local ok, why = owner:SelectWeapon(name)
	if ok then
		Out.Status.Value = `took out {name}`
	elseif why == Failure.NotFound then
		-- A Failure compares with ==: this one says the player does not carry it.
		Out.Status.Value = `you carry no {name}`
	else
		Out.Status.Value = `refused: {why.Name}`
	end
	-- The game may still hold the old one, in a seat that allows no weapons: read it back.
	Out.Held.Value = owner.Weapon or ""
end

In.Next.Changed:Connect(function()
	local owner = Players.Owner()
	if not owner then return end
	local weapons = owner.Weapons or {}
	if #weapons == 0 then
		Out.Status.Value = "you carry nothing"
		return
	end
	-- The slot of the one in hand; 0 with empty hands, so that the first comes next.
	local slot = 0
	for index, name in ipairs(weapons) do
		if name == owner.Weapon then slot = index end
	end
	draw(owner, weapons[slot % #weapons + 1])
end)

In.Draw.Changed:Connect(function()
	local owner = Players.Owner()
	if owner and In.Name.Value ~= "" then draw(owner, In.Name.Value:lower():trim()) end
end)
```

## Loadout 3: Armory

```lua
--@name Loadout 3: Armory
-- Step 3 of 3 in examples/loadout. Shows: a chip that hands things to whoever uses it: armor,
-- a weapon and the weapon taken out, with every refusal told to the console.
-- Try it: look at the chip and press the use key. You get armor, a pistol, and hold it. Armor
-- sets how much (50 if nothing is wired). Served counts the players, Last names the latest one.
-- Armor and choosing a weapon need PlayerControl, giving one needs Sent as well: a server
-- leaves both to admins at first. Chip.Allows asks before the chip promises anything.
local Armor = Chip.Input("Armor", PortType.Number)
local Out = Chip.Outputs { Served = PortType.Number, Last = PortType.String, Open = PortType.Boolean }

local PISTOL_PATH, PISTOL_NAME = "weapons/usp/usp.sent", "usp"
local USUAL_ARMOR = 50
local served = 0

-- A switched-off library answers every call with Failure.NotAllowed: better to know beforehand.
local isOpen = Chip.Allows(Library.PlayerControl) and Chip.Allows(Library.Sent)
Out.Open.Value = isOpen
if not isOpen then print("this server does not let your chips arm players") end

-- assert stops the chip with the message when a value is missing: for what must never happen,
-- not for a refusal, which is an answer.
local function told(what, ok, why)
	assert(what, "told() needs a name for what was tried")
	if not ok then print(`{what}: {why.Name}`) end
	return ok
end

-- The event hands over who pressed; nobody when the chip may not see them.
Chip.Used:Connect(function(player)
	if not isOpen or not player then return end

	local armor = if Armor.Value > 0 then Armor.Value else USUAL_ARMOR
	-- The game lets a player carry only so much: more than that is Failure.BadValue.
	told("armor", player:SetArmor(armor))
	-- A weapon they carry already becomes its ammunition.
	if told("weapon", player:GiveWeapon(PISTOL_PATH)) then
		told("draw", player:SelectWeapon(PISTOL_NAME))
	end

	served += 1
	Out.Served.Value, Out.Last.Value = served, player.Name
end)
```
