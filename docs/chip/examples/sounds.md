# Examples: sounds

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/sounds`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Sounds 1: Bell

```lua
--@name Sounds 1: Bell
-- Step 1 of 2 in examples/sounds. Shows: a sound played once, on the chip itself, louder or
-- quieter and higher or lower than it was recorded.
-- Try it: pulse Ring and the chip clicks; Pitch sets how high (1 is as recorded, 0.25 to 4),
-- Rung counts the rings. Everyone near the chip hears it.
-- A server can switch sounds off for chips, or for everything; then Ring says why in the console.
-- Next: 2_siren keeps a sound running and changes it while it plays.
local In = Chip.Inputs { Ring = PortType.Trigger, Pitch = PortType.Number }
local Rung = Chip.Output("Rung", PortType.Number)

-- A sound is named by the path of its sound file, as a Sound Emitter names it.
local BELL = "sounds/kenney/ui/ui.button.press.sound"
local VOLUME = 0.8

local chip = Entities.Self()
local rung = 0

In.Ring.Changed:Connect(function()
	local pitch = In.Pitch.Value > 0 and In.Pitch.Value or 1
	-- PlayOn plays where the thing is and moves with it; Play takes a place instead.
	local done, why = Sound.PlayOn(BELL, chip, VOLUME, pitch)
	-- More than ten a second and the server says no: this ring is skipped.
	if not done then print("no sound:", why) return end

	rung += 1
	Rung.Value = rung
end)
```

## Sounds 2: Siren

```lua
--@name Sounds 2: Siren
-- Step 2 of 2 in examples/sounds. Shows: a sound that keeps playing as a handle of its own, set
-- while it plays and stopped again.
-- Try it: set On to true and the chip hums, rising and falling; false stops it. Playing says
-- whether it runs. A player who joins later hears it too.
-- A looping sound goes when the chip stops or is removed. A server allows a player only a few.
local On = Chip.Input("On", PortType.Boolean)
local Playing = Chip.Output("Playing", PortType.Boolean)

local HUM = "sounds/kenney/ui/ui.button.press.sound"
-- The pitch swings between these, once up and down in SWING seconds.
local LOW, HIGH, SWING = 0.6, 1.8, 2
local STEP = 0.1

local chip = Entities.Self()
local siren, passed = nil, 0

On.Changed:Connect(function()
	if On.Value and not siren then
		-- LoopOn starts the sound again whenever it ends, where the thing is; Loop takes a place.
		local made, why = Sound.LoopOn(HUM, chip, 0.5, LOW)
		if not made then print("no sound:", why) end
		siren = made
	elseif not On.Value and siren then
		siren:Stop()
		siren = nil
	end

	Playing.Value = siren ~= nil
end)

Chip.Every(STEP, function()
	if not siren then return end

	passed += STEP
	local swing = (math.sin(passed / SWING * 2 * math.pi) + 1) / 2
	-- A pitch past what a sound may have is pulled back into it; Pitch reads what holds.
	siren:SetPitch(LOW + (HIGH - LOW) * swing)
end)
```
