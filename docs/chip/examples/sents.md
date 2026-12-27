# Examples: sents

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/sents`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Entities of the game: Spawner

```lua
--@name Entities of the game: Spawner
-- Shows: Sandbox's own entities made by a chip, by the path of their .sent file, and a weapon
-- put into the owner's hands.
-- Try it: pulse Chair and an office chair stands beside the chip, pulse Guard and a friendly NPC
-- with it; pulse Arm and you hold a pistol. Clear removes what the chip made, Made counts it.
-- Making entities is for admins only unless the server opens it, and counts against Sandbox's
-- own limits like something spawned by hand. They go when the chip stops or is removed.
local In = Chip.Inputs {
	Chair = PortType.Trigger, Guard = PortType.Trigger, Arm = PortType.Trigger, Clear = PortType.Trigger,
}
local Made = Chip.Output("Made", PortType.Number)

local CHAIR = "entities/sents/chairs/office-chair.sent"
local GUARD = "entities/sents/npc/combat_npc_friendly.sent"
local PISTOL = "weapons/usp/usp.sent"

local chip = Entities.Self()
local made = {}

local function make(path, beside)
	-- The place is where the thing stands, exactly: nothing looks for free room as the spawn menu does.
	local thing, why = Sent.Create(path, chip.Position + chip.Angles.Right * beside + Vector3(0, 0, 20))
	-- A path that names no entity is Failure.NotFound, one too many Failure.TooMany.
	if not thing then print("nothing made:", why) return end

	table.insert(made, thing)
	Made.Value = #made
end

In.Chair.Changed:Connect(function() make(CHAIR, 60) end)
In.Guard.Changed:Connect(function() make(GUARD, -60) end)

In.Arm.Changed:Connect(function()
	-- A weapon in hand needs PlayerControl as well; a path that is no weapon is Failure.NotPossible.
	local done, why = Players.Owner():GiveWeapon(PISTOL)
	if not done then print("no weapon:", why) end
end)

In.Clear.Changed:Connect(function()
	for _, thing in ipairs(made) do thing:Remove() end
	made = {}
	Made.Value = 0
end)
```
