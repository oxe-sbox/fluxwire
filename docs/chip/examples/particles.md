# Examples: particles

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All examples](README.md)

The three steps of `examples/particles`, as the chip editor lists them under Examples. Each is a whole script: open it there, or paste it into a new file.

## Particles 1: Fountain

```lua
--@name Particles 1: Fountain
-- Step 1 of 3 in examples/particles. Shows: an emitter is made and its settings shape what it sends out.
-- Try it: place the chip and blue dots spray out above it and fall like water.
-- Particle emitters are for admins only unless the server opens them. They go when the chip stops or is removed.
-- Next: 2_campfire runs two emitters with different looks and switches them with an input.

-- An emitter has no model: it is a place particles come from. Refused, the call gives nil and why.
local fountain, why = Particles.Create(Entities.Self().Position + Vector3(0, 0, 60))
if not fountain then print("no emitter:", why) return end

-- It starts as a slow white glow. Each Set call changes one thing about the particles to come.
fountain:SetTexture(ParticleTexture.Dot)
fountain:SetTint(Color.FromBytes(90, 180, 255))
fountain:SetRate(80) -- particles a second, 100 at most
fountain:SetLifetime(1.5) -- seconds each one lives; it fades out over them
fountain:SetSize(5)
fountain:SetSpeed(120) -- away from the emitter, in every direction
fountain:SetGravity(Vector3(0, 0, -260)) -- a pull on every particle: downwards they fall

-- A number past a setting's range is pulled back into it, so read a setting to see what holds.
print(fountain.Rate, "particles a second for", fountain.Lifetime, "seconds each")
```

## Particles 2: Campfire

```lua
--@name Particles 2: Campfire
-- Step 2 of 3 in examples/particles. Shows: two emitters with different looks at one place, and
-- an input that switches them.
-- Try it: place the chip and a fire burns above it, flames that glow and smoke that rises. Set
-- Douse to true and the flames stop at once while the smoke thins out; Burning says which it is.
-- Particle emitters are for admins only unless the server opens them. They go when the chip stops or is removed.
-- Next: 3_fireworks makes emitters when they are needed, moves them and removes them again.
local Douse = Chip.Input("Douse", PortType.Boolean)
local Burning = Chip.Output("Burning", PortType.Boolean)

local FLAME_RATE, SMOKE_RATE, EMBER_RATE = 45, 10, 2
local hearth = Entities.Self().Position + Vector3(0, 0, 12)

local flames, why = Particles.Create(hearth)
if not flames then print("no emitter:", why) return end
-- Additive particles add their light to what is behind them: many together glow brighter.
flames:SetTexture(ParticleTexture.Glow)
flames:SetAdditive(true)
flames:SetTint(Color.Orange)
flames:SetSize(26)
flames:SetLifetime(0.7)
flames:SetSpeed(8)
flames:SetRadius(6) -- they start anywhere in a ball of this size, not all at one point
flames:SetGravity(Vector3(0, 0, 70)) -- a pull upwards: flames rise

local smoke, whySmoke = Particles.Create(hearth + Vector3(0, 0, 24))
if not smoke then print("no emitter:", whySmoke) return end
-- Smoke covers what is behind it, so it is not additive; a half-clear tint keeps it thin.
smoke:SetTexture(ParticleTexture.Smoke)
smoke:SetTint(Color.Gray:WithAlpha(0.5))
smoke:SetSize(22)
smoke:SetLifetime(3)
smoke:SetSpeed(6)
smoke:SetRadius(6)
smoke:SetGravity(Vector3(0, 0, 35))

local function light(burning)
	-- A rate of 0 sends nothing new; what is in the air lives out its time.
	flames:SetRate(burning and FLAME_RATE or 0)
	smoke:SetRate(burning and SMOKE_RATE or EMBER_RATE)
	Burning.Value = burning
end

Douse.Changed:Connect(function(doused)
	light(not doused)
end)
light(not Douse.Value)
```

## Particles 3: Fireworks

```lua
--@name Particles 3: Fireworks
-- Step 3 of 3 in examples/particles. Shows: emitters made when they are needed, moved while they
-- send, a burst, and removed again so that the server's cap is never reached.
-- Try it: place the chip and pulse Launch: a rocket climbs with a trail of sparks, bursts in a
-- random colour and is gone. Set Show to true and rockets start by themselves. Flying says how
-- many are in the air, Launched counts them all.
-- Particle emitters are for admins only unless the server opens them. They go when the chip stops or is removed.
local In = Chip.Inputs { Launch = PortType.Trigger, Show = PortType.Boolean }
local Out = Chip.Outputs { Flying = PortType.Number, Launched = PortType.Number }

-- A server allows a player only so many emitters (16 unless it was changed). Every rocket holds
-- one from its start until its sparks have faded, so the chip never flies more than this.
local MAX_FLYING = 5
local FRAME = 0.05
local CLIMB = 260
local LOW, HIGH = 180, 300
local SPREAD = 60
local STARS, STAR_LIFE = 90, 1.3
-- A little longer than a star lives, so that none is cut off when its emitter is removed.
local FADE = STAR_LIFE + 0.2
-- The shortest and the longest wait between two rockets of the show.
local GAP_MIN, GAP_MAX = 0.3, 0.9

local base = Entities.Self().Position + Vector3(0, 0, 20)
local random = Random()
local flying, launched = 0, 0

local function count(change)
	flying += change
	Out.Flying.Value = flying
end

-- One rocket from start to end. It waits on the way, so it runs as a task of its own and
-- several of them fly side by side.
local function rocket()
	if flying >= MAX_FLYING then return end

	local from = base + random:VectorInCube(SPREAD):WithZ(0)
	local trail, why = Particles.Create(from)
	if not trail then print("no rocket:", why) return end
	count(1)
	launched += 1
	Out.Launched.Value = launched

	trail:SetTexture(ParticleTexture.Spark)
	trail:SetAdditive(true)
	trail:SetTint(Color.Orange)
	trail:SetRate(50)
	trail:SetLifetime(0.4)
	trail:SetSize(3)
	trail:SetSpeed(15)

	-- The climb: an emitter is moved as any object of the chip's, and its particles stay behind.
	local height, top = 0, random:Float(LOW, HIGH)
	while height < top do
		height += CLIMB * task.wait(FRAME)
		trail:SetPosition(from + Vector3(0, 0, height))
	end

	-- The burst: no more trail, then one push of many particles with another look.
	trail:SetRate(0)
	trail:SetTexture(ParticleTexture.Glow)
	trail:SetTint(Color.FromHsv(random:Float(360), 0.9, 1))
	trail:SetSize(6)
	trail:SetSpeed(random:Float(140, 240))
	trail:SetLifetime(STAR_LIFE)
	trail:SetGravity(Vector3(0, 0, -150))
	trail:Burst(STARS)

	-- Removed only when the last star has faded: Remove takes the particles in the air along.
	task.wait(FADE)
	trail:Remove()
	count(-1)
end

In.Launch.Changed:Connect(function()
	task.spawn(rocket)
end)

-- The show: while the input is true a rocket starts every now and then.
while true do
	if In.Show.Value then task.spawn(rocket) end
	task.wait(random:Float(GAP_MIN, GAP_MAX))
end
```
