# The Chip

A chip is a FluxWire part that runs a script you write in Lua.
This page takes you from placing your first chip to scripts that read the world, draw on screens and react to what happens in the game.

## Contents

- [What a chip is](#what-a-chip-is)
- [Placing a chip](#placing-a-chip)
- [The editor](#the-editor)
- [A first script](#a-first-script)
- [Inputs and outputs](#inputs-and-outputs)
- [Events](#events)
- [Tasks and time](#tasks-and-time)
- [Directives](#directives)
- [Values](#values)
- [The world](#the-world)
- [What the host allows](#what-the-host-allows)
- [Errors, the step budget and limits](#errors-the-step-budget-and-limits)
- [Where print goes](#where-print-goes)
- [Where to go next](#where-to-go-next)

## What a chip is

A chip is a part you place in the world, like a gate or a button. Its script declares the chip's inputs and outputs. From then on it is a part like any other: wires connect its ports to buttons, sensors, screens and thrusters.

The script runs on the server. Other players see a chip's name and its ports, not its text. The host and admins can read every script unless the host switches that off, and you are told each time.

![Several chips in the world with screens and holograms](../../images/chips.jpg)

Gates and chips do the same job at different sizes. Pick by what you are building:

| Use gates when | Use a chip when |
|---|---|
| The logic is a handful of operations: compare, add, select | The logic has state: counters, sequences, modes |
| You want to see the circuit in the world and follow its wires | Something happens over time: timers, blinking, animation |
| Everyone on the server should be able to build it | You handle text, lists or maths that would take dozens of gates |
| | You want to reach the world: find entities, read players, spawn props, draw on a screen, react to events |

> [!NOTE]
> On a server, only admins place chips until the host opens them to everyone. If you may not, the game tells you: "This server does not let you place chips".

## Placing a chip

Open the spawn menu, go to its FluxWire tab and pick the Chip tool. The tool does four things, depending on what you aim at:

| You aim at | Left click | Right click |
|---|---|---|
| The world | Place a chip with the script that is in front in the editor | Open the editor |
| A chip of yours | Upload the script in front to that chip | Open that chip's script in the editor |

The usual round: right click to open the editor, write the script, then left click in the world to place the chip. To change a chip later, right click it, edit its script, and left click it again. Once you have clicked a chip, the editor's **Upload** button does the same without leaving the editor.

<!-- picture to come: ![The Chip tool aimed at a placed chip, with its two actions shown](../../images/chip-tool.jpg) -->

A chip that gets a new script starts over: the script runs again from the top, and what the old script made in the world (props, holograms, sounds) is removed.

## The editor

![The chip editor with a script open](../../images/chip-editor.jpg)

| Part of the editor | What it does |
|---|---|
| File list, on the left | **Scripts**: your saved scripts in folders. The page icon makes a new script, the folder icon a new folder, the disk saves the tab in front (Ctrl+S). Right click a script to rename, duplicate, move or delete it, and a folder to make a script inside it. Below it, **Ports** lists the inputs and outputs of the script in front, and **Outline** its functions. |
| Tabs | One tab for each open script. Right click a tab to save it or to close tabs: this one, the others, those to its right, or all. |
| Buttons beside the tabs | Five icons; rest the mouse on one to read its name: **Upload**, **Live**, **Find** (Ctrl+F), **Reference** and **Options**. Upload and Live show once the tool knows a chip: after a left or right click on a chip of yours. |
| Code | Highlighting, suggestions while you type (Ctrl+Space asks for them), and a note on what a name is when you rest the mouse on it. |
| Bar under the code | The result of the check: `Runs — 1 input, 1 output`, or the line of the problem. Click it to jump to the problem, press F5 to check again. On the right, the console's last line and the cursor position. |
| Console | What your chips print, and the reason a chip stopped. Click **Console** in the bar to open it. |

### The check

The editor checks your script a moment after you stop typing. The check runs on your machine: the server only gets a script when you place or upload it. If the script has a problem, the bar names the line.

### Upload and Live

**Upload** sends the script in front to the chip you last used the tool on. It is the same as a left click on that chip, without leaving the editor.

**Live** does the upload for you: a second after you stop typing, if the check finds that the script runs. It is handy while you tune numbers or a drawing. Remember that every upload starts the chip over.

### Files, the template and the Examples folder

Scripts are saved in the file list, in folders if you like. A script named `template` is special: every new script starts as a copy of it. Change it to how you like to begin, and save. Delete it to start from the built-in one again.

The file list also holds an `examples` folder with 25 topics, most of them in three steps that build on each other, from a first port to a touchscreen music player. Each example starts with a comment that says what it shows and how to try it. Open one, place it, change it.

### The reference

The **Reference** button opens the reference in a tab of its own. F1 on a word in your code looks that word up.

| In the reference | What you find |
|---|---|
| Getting started | How a chip works, step by step. Every example opens in a tab. |
| What chips may do here | The libraries of the server you are on, as they are switched right now. |
| Keys | What the editor's keys do. |
| Coding with an AI | A prompt to copy, see below. |
| Libraries, events, value types, handle types, enums | Every name a script can use, with its signature and a description. A search box finds a name or a word. |

<!-- picture to come: ![The reference open in the chip editor](../../images/chip-editor-reference.jpg) -->

### Copying the AI prompt

Under **Coding with an AI** the reference holds a prompt that explains chips to an AI chat: the language, how a chip runs, the limits of the server you are on, and every function. Copy it, paste it into a chat, and replace its last line with what your chip should do. Paste the script you get back into a new tab. The bar under the code says whether it runs.

### Keys worth knowing

| Key | What it does |
|---|---|
| F5 | Check the script now |
| Ctrl+S | Save the tab in front |
| Ctrl+F | Find in this script |
| Ctrl+Space | Suggestions for what can stand here |
| F1 | Look the word at the caret up in the reference |
| F2 | Rename a name of the script everywhere it is used |
| F8 | Go to the line of the script's problem |
| F12 or Ctrl+click | Go to where a name is declared |
| Ctrl+/ | Make the selected lines comments, or code again |
| Ctrl+D | Duplicate the line or the selected lines |
| Alt+Up, Alt+Down | Move the line or the selected lines |

The **Options** button sets the colour theme, the text size, whether the script is checked while you type, and Vim keys. Options are kept on your machine and change nothing about what a chip may do.

## A first script

This builds a countdown in four small steps. Type each step into the editor, place or upload the chip, and try it before you go on.

### Step 1: an input and an output

```lua
--@name Doubler

local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)

Out.Value = A.Value * 2
```

`Chip.Input` and `Chip.Output` declare a port and give it back. `A.Value` reads the input, and assigning `Out.Value` sends a value on.

Try it: wire a Constant or a Dial into A and wire Out into a Display. Out does not follow. The script ran once, top to bottom, when the chip was placed, and at that time A was still 0.

<!-- picture to come: ![A chip between a Dial and a Display, with wires on its ports](../../images/chip-first-script.jpg) -->

### Step 2: react to a change

```lua
--@name Doubler

local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)

A.Changed:Connect(function(value)
	Out.Value = value * 2
end)

-- No change has happened yet, so the output gets its first value by hand.
Out.Value = A.Value * 2
```

Every input has an event named `Changed`. The function you connect runs each time the wire brings a new value. Between changes nothing runs: a chip that only listens costs nothing.

Try it: turn the Dial. Out follows.

### Step 3: remember something

```lua
--@name Adder

local A = Chip.Input("A", PortType.Number)
local Add = Chip.Input("Add", PortType.Trigger)
local Reset = Chip.Input("Reset", PortType.Trigger)
local Total = Chip.Output("Total", PortType.Number)

local total = 0

Add.Changed:Connect(function()
	total += A.Value
	Total.Value = total
end)

Reset.Changed:Connect(function()
	total = 0
	Total.Value = total
end)
```

A trigger port carries a pulse, not a value. Its `Changed` is the pulse itself. The variable `total` lives as long as the chip does, so the chip remembers what it has added so far.

Try it: wire Buttons into Add and Reset. Each press of Add adds the Dial's number to Total.

### Step 4: something over time

```lua
--@name Countdown

local A = Chip.Input("A", PortType.Number)
local Add = Chip.Input("Add", PortType.Trigger)
local Reset = Chip.Input("Reset", PortType.Trigger)
local Total = Chip.Output("Total", PortType.Number)
local Done = Chip.Output("Done", PortType.Trigger)

local total = 0

Add.Changed:Connect(function()
	total += A.Value
	Total.Value = total
end)

Reset.Changed:Connect(function()
	total = 0
	Total.Value = total
end)

-- Once a second, for as long as the chip lives.
Chip.Every(1, function()
	if total <= 0 then return end
	total = math.max(total - 1, 0)
	Total.Value = total
	if total == 0 then Done:Pulse() end
end)
```

`Chip.Every` runs a function on a beat. Here it takes one off the total each second, and when the total reaches zero the trigger output `Done` fires once with `Done:Pulse()`.

Try it: set the Dial to 10 and press Add. Total counts down, and Done pulses at zero.

That is the shape of most chips: ports at the top, state in local variables, functions connected to events, and a beat or a loop for what happens over time.

## Inputs and outputs

### Declaring ports

```lua
local Speed = Chip.Input("Speed", PortType.Number)
local Go = Chip.Input("Go", PortType.Boolean)
local Thrust = Chip.Output("Thrust", PortType.Number)
```

The rules for a port:

- It is declared at the top level of the script, not inside a function, a loop or an `if`.
- Its name and its type are written out in the call. The game reads the ports from the text of the script, without running it. That is why a chip has its ports before it runs and keeps them when it stops.
- Its name starts with an upper-case letter.
- Without a type, a port is a number.

`Chip.Inputs` and `Chip.Outputs` declare several ports at once, in the order written, and give a table of them by name:

```lua
local In = Chip.Inputs { Speed = PortType.Number, Go = PortType.Boolean }
local Out = Chip.Outputs { Thrust = PortType.Number, Ready = PortType.Trigger }

In.Go.Changed:Connect(function(go)
	Out.Thrust.Value = if go then In.Speed.Value else 0
	if go then Out.Ready:Pulse() end
end)
```

### Port types

| Type | Carries | An input with no wire reads |
|---|---|---|
| `PortType.Number` | A number | `0` |
| `PortType.Boolean` | `true` or `false` | `false` |
| `PortType.Vector3` | A `Vector3` | A zero vector |
| `PortType.String` | Text | `""` |
| `PortType.Trigger` | A pulse | The number of pulses so far. What you want is its `Changed`: it runs on every pulse |
| `PortType.Entity` | A player, an NPC or an object, as a handle | `nil` |
| `PortType.Array` | A table of values, 1 to n: numbers, booleans, strings, vectors and entities | An empty table |
| `PortType.Link` | A FluxWire part itself. Inputs only, wired from a part's Link output | `nil` |
| `PortType.Screen` | A Chip Screen itself. Inputs only, wired from a Chip Screen's Link output | `nil` |

Every FluxWire part has a Link output. Wire it into a Link input and the chip holds the part itself and can set its inputs by name. See [The world](#the-world).

### Reading and writing

| You write | What happens |
|---|---|
| `A.Value` | Reads the input, at any time |
| `A.Changed:Connect(f)` | Runs `f(value)` on every change, and on every pulse of a trigger input |
| `A.Pressed:Connect(f)`, `A.Released:Connect(f)` | Boolean inputs only: runs `f()` when the input becomes true, or false |
| `Out.Value = x` | Sends the value on. It goes out once, at the end of the run: of several assignments in a row, the last one counts |
| `Out:Pulse()` | Fires a trigger output once |
| `A.Name`, `Out.Name` | The port's name |

`Chip.ActiveWhile(input)` makes a boolean input the chip's switch. While that input is false, the events of the other inputs, `Chip.Every`, `Chip.Tick` and the game's events do not run. Values are still read, and the switch's own events still run.

Look at a chip with a FluxWire tool in your hands to see its card: its ports and the values they hold right now.

<!-- picture to come: ![The card of a chip, with its ports and their live values](../../images/chip-card.jpg) -->

## Events

An event is a value with two methods. `Connect` runs your function every time the event happens and gives back a connection. `Once` runs it the next time only.

```lua
--@name Use me

local Presses = Chip.Output("Presses", PortType.Number)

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
	if presses >= LIMIT then used:Disconnect() end
end)
```

A connection has `Disconnect()`, which ends it, and `Connected`, which tells whether its function still runs.

### The events there are

| Event | The handler gets | When |
|---|---|---|
| `input.Changed` | `value` | An input changed, or a trigger input was pulsed |
| `input.Pressed`, `input.Released` | nothing | A boolean input became true, or false |
| `Chip.Used` | `player` | Someone pressed the use key on the chip |
| `Chip.Removed` | nothing | The chip is being removed: a short last run, up to its first wait |
| `Chip.Tick` | `seconds` | Every tick. See the note below |
| `Players.Joined`, `Players.Left` | `name`, `steamId` | Someone joined or left the server |
| `Players.Spawned` | `player` | A player spawned or respawned |
| `Players.Died` | `player`, `attacker` | A player died. `attacker` may be nil |
| `Players.Hurt` | `player`, `damage` | A player took damage |
| `Players.Killed` | `player`, `victim` | A player killed another player or an NPC |
| `Players.EnteredSeat`, `Players.LeftSeat` | `player`, `seat` | A player sat down in a seat or a vehicle, or got up |
| `Entities.Created` | `entity` | A player spawned something the chip may see |
| `Entities.Died` | `entity`, `attacker` | An NPC or another thing with health died |
| `Entities.Hurt` | `entity`, `damage` | An NPC or another thing with health took damage |
| `Entities.Exploded` | `explosion` | Something blew up |
| `Chat.Said` | `player`, `text` | A player wrote in the chat |
| `Input.KeyPressed`, `Input.KeyReleased` | `action` | The chip's owner pressed or let go one of their keys |
| `screen.Touched` | `x`, `y`, `player` | A player looked at a Chip Screen and pressed the use key |
| `screen.Released` | `player` | The player who touched the screen let go |

A hit comes as a `Damage` value (`damage.Damage`, `damage.Attacker`, `damage:HasTag(DamageTag.Fall)`), an explosion as an `Explosion` (`explosion.Position`, `explosion.Radius`, `explosion.Damage`).

### How handlers run

- A handler runs in the chip's next tick, not in the moment the thing happens.
- A handler may wait with `task.wait`. It is a task of its own.
- At most 4 events are handled in a tick, with 16 waiting. More than that are dropped.
- A handler of a game event costs 10 steps before its first line runs. A handler of an input costs nothing up front.
- An event only tells about players and objects the chip may see.
- The events of a library the host has switched off never fire.

> [!NOTE]
> `Chip.Tick` runs every tick, costs 12 steps each time and keeps the chip awake. A loop that waits, or `Chip.Every`, is the cheaper way to repeat something.

## Tasks and time

A chip has no coroutine library. Tasks take its place.

| Call | What it does |
|---|---|
| `task.wait(seconds)` | Pauses the script, or the handler it is in, and goes on after that time, at the next tick at the earliest. Returns the seconds that really passed. `task.wait()` waits one tick |
| `Chip.Every(seconds, f)` | Runs `f(dt)` every so many seconds, at most once a tick, with the seconds that really passed. Returns a connection: `Disconnect` ends the beat |
| `task.spawn(f, ...)` | Runs `f` now as a task of its own, with the further arguments. Where `f` waits, the caller goes on. Returns the task |
| `task.delay(seconds, f, ...)` | Runs `f` after that time, as a task of its own. Returns the task |
| `task.cancel(task)` | Ends a task: one that waits ends at once, one that runs ends at its next wait, a delayed one never begins. Returns false when it had ended already |
| `t.Status` | Where a task `t` stands: `TaskStatus.Running`, `TaskStatus.Waiting`, `TaskStatus.Done` or `TaskStatus.Cancelled` |

### A loop that waits

The plainest way to do something again and again is a loop at the end of the script, with a wait in it:

```lua
--@name Blinker

local On = Chip.Input("On", PortType.Boolean)
local Light = Chip.Output("Light", PortType.Boolean)

local lit = false
while true do
	lit = On.Value and not lit
	Light.Value = lit
	task.wait(0.5)
end
```

While a chip waits it costs nothing.

> [!WARNING]
> Never loop without waiting. A loop without a wait spends the chip's whole step budget, and the server stops the chip.

### Later, unless

`task.delay` with `task.cancel` gives you "do this later, unless something happens first":

```lua
--@name Door timer

local Open = Chip.Input("Open", PortType.Trigger)
local Door = Chip.Output("Door", PortType.Boolean)

local closing

Open.Changed:Connect(function()
	-- A pulse while the door is open starts its time anew.
	if closing then task.cancel(closing) end
	Door.Value = true
	closing = task.delay(5, function()
		Door.Value = false
	end)
end)
```

### Side by side

`task.spawn` starts a sequence that runs beside the rest of the script:

```lua
--@name Warning light

local Lamp = Chip.Output("Lamp", PortType.Boolean)

local function blink(seconds)
	while true do
		Lamp.Value = not Lamp.Value
		task.wait(seconds)
	end
end

-- Runs blink at once, up to its first wait. From here two tasks run.
local blinking = task.spawn(blink, 0.25)

task.wait(5)
task.cancel(blinking)
Lamp.Value = false
```

### What runs when

Only one piece of a chip's code runs at a time, and nothing cuts in while it runs. Another task, a handler or a timer gets its turn only where the code waits. So two lines that follow each other without a wait between them always run together.

Within one tick, a chip's code runs in this order:

1. The handlers of inputs that changed.
2. `Chip.Tick`.
3. The game's events.
4. The code whose wait is over: the wait that was due first goes first.

When a chip stops, because of an error, a limit, its removal or a new script, every task ends, every handler is disconnected, and what the chip made in the world is removed. `Chip.Removed` runs before that when the chip is removed or gets a new script.

## Directives

Comments that start with `--@` are for the game, not for Lua. They stand at the top of the script, before the first line of code.

| Directive | Meaning |
|---|---|
| `--@name Text` | What the chip is called in the world and in the console |
| `--@author Text` | Who wrote the script, shown with the chip's name |
| `--@version 1` | The version of the chip language the script is written for. Leave it out: a script without it is version 1 |
| `--@server` | The script runs on the server. Every chip does, so the line changes nothing |

Any other word after `--@` is an error, and the editor tells you about it.

```lua
--@name Vault lock
--@author Someone

local Code = Chip.Input("Code", PortType.Number)
local Open = Chip.Output("Open", PortType.Boolean)

Code.Changed:Connect(function(code)
	Open.Value = code == 4711
end)
```

## Values

Besides numbers, booleans, strings and tables, a script works with a few value types of the game. Fields are read with a dot (`v.Length`), methods are called with a colon (`v:Dot(w)`). A value is never changed in place: every operation gives a new one.

| Type | Made with | Some of what it has |
|---|---|---|
| `Vector3` | `Vector3(x, y, z)`, `Vector3.Zero`, `Vector3.Up`, `Vector3.Forward` | `x`, `y`, `z`, `Length`, `Normal`, `:Distance(other)`, `:Dot(other)`, `:WithZ(z)`, and `+ - * /` |
| `Angles` | `Angles(pitch, yaw, roll)`, `Angles.Zero` | `pitch`, `yaw`, `roll` in degrees, `Forward`, `Right`, `Up`, `:WithYaw(yaw)` |
| `Color` | `Color(r, g, b)` with parts from 0 to 1, `Color.FromBytes(r, g, b)` with parts from 0 to 255, `Color.FromHsv(hue, saturation, value)`, `Color.Red`, `Color.White` | `r`, `g`, `b`, `a`, `Hex`, `:WithAlpha(a)`, `:Lighten(fraction)`, `:Darken(fraction)` |
| `Random` | `Random(seed)`, or `Random()` for a different draw every time | `:Float(min, max)`, `:Int(min, max)`, `:FromList(list)`, `:Shuffle(list)` |
| Enum member | `PortType.Number`, `EntityType.Prop`, `Failure.NotAllowed` | Compares with `==`. `Name` is its text, `Value` its number |

```lua
local chip = Entities.Self()

-- A direction is a vector one unit long: times a distance, added to a point, it is a place.
local above = chip.Position + Vector3.Up * 50
local ahead = chip.Position + chip.Angles.Forward * 100

local tint = Color.Lerp(Color.Red, Color.Blue, 0.5):WithAlpha(0.8)
print(above:Distance(ahead), Angles(0, 90, 0).Forward, tint.Hex)
```

Directions follow the game's axes: `Vector3.Forward` is 1 0 0, `Vector3.Left` is 0 1 0 and `Vector3.Up` is 0 0 1. Angles are in degrees, but `math.sin` and `math.cos` take radians.

`type(value)` names these types too: `"Vector3"`, `"Angles"`, `"Color"`, and for a handle `"Player"`, `"Prop"` and so on.

## The world

### Handles

A chip holds a player or an object as a handle. These calls give handles:

| Call | Gives |
|---|---|
| `Entities.Self()` | The chip itself |
| `Entities.Find(EntityType.Prop)` | What the chip may see of one type, as a list. At most 64 |
| `Entities.FindInSphere(center, radius)` | The objects within the radius, the nearest first. At most 64. Players and the chip itself are left out |
| `Entities.Trace(from, to)` | A ray: a table with `Hit`, `Position`, `Normal` and `Entity`, the handle of what it hit |
| `Players.All()` | Every player, as a list |
| `Players.Owner()` | The chip's owner, or nil while they are not in the game |
| `Players.Find(name)` | The players whose name holds the text |
| `Prop.Create`, `Hologram.Create`, `Hologram.FromMesh`, `Particles.Create`, `Sound.Loop`, `Sent.Create` | The thing the chip just made |
| An Entity, Link or Screen input | What the wire brings |
| An event | The player or object it is about |

A handle's fields are read at the moment you ask. Every handle has:

| Member | What it is |
|---|---|
| `IsValid` | Whether the object still exists and the chip may see it |
| `Name`, `Id` | Its name, and its id as text |
| `Position`, `Angles` | Where it is and how it is turned. A player's angles are where they look |
| `Owner`, `IsOwn` | Who owns it, and whether that is the chip's owner |
| `BoxSize`, `BoxCenter` | The box around it |
| `:IsA(type)` | Whether it is of a type or has a capability |
| `:ToWorld(point)`, `:ToLocal(point)` | A point of its own space as a point of the world, and back |
| `:SetPosition(position)`, `:SetAngles(angles)`, `:Remove()` | Changes. See [What the host allows](#what-the-host-allows) |

Two handles of the same player are equal with `==`, and two handles of the same thing have the same `Id`.

### Types and capabilities

A handle has a type, which `type(obj)` names. A type decides what a handle has. What several types share is a capability.

| Type | What it is | Its capabilities |
|---|---|---|
| `Player` | A player on the server | Damageable, Movable |
| `NPC` | One of the game's NPCs | Damageable, Movable, Modeled |
| `Prop` | A model with a body, as the spawn menu and `Prop.Create` make them | Damageable, Physical, Modeled |
| `Vehicle` | A vehicle with wheels | Physical, Modeled, Seat |
| `Hologram` | A model without a body, made by `Hologram.Create` | Modeled |
| `Emitter` | A source of particles, made by `Particles.Create` | none |
| `Sound` | A sound that keeps playing, made by `Sound.Loop` | none |
| `Part` | A FluxWire part: a gate, a screen, the chip itself | Physical, Modeled |
| `Screen` | A Chip Screen. It is a Part too | Physical, Modeled |
| `Entity` | Anything else, such as one of the game's own entities | What its parts make it: Physical with a body, Modeled with a model |

A `Player` and an `NPC` are both a `Character`: they have `EyePosition`, `AimDirection`, `IsOnGround`, `Seat` and `Weapon`.

| Capability | What it adds |
|---|---|
| `Capability.Damageable` | `Health`, `MaxHealth`, `:SetHealth(health)` |
| `Capability.Movable` | `Velocity`, `:SetVelocity(velocity)`, `:AddVelocity(velocity)` |
| `Capability.Physical` | `Mass`, `Frozen`, `:SetFrozen(frozen)`, `:ApplyImpulse(impulse)`, gravity and damping, and all of Movable |
| `Capability.Modeled` | `Model`, `Color`, `:SetColor(color)` |
| `Capability.Seat` | `IsOccupied`, `Occupant`, `:Eject()` |

`obj:IsA(EntityType.Vehicle)` asks for a type, `obj:IsA(Capability.Physical)` for a capability.

> [!WARNING]
> Ask with `IsA` before you call what only some handles have. Reading a field a handle lacks gives nil, but calling a method it lacks is an error that stops the chip.

```lua
--@name Tint my props

local Paint = Chip.Input("Paint", PortType.Trigger)
local Count = Chip.Output("Count", PortType.Number)

Paint.Changed:Connect(function()
	local found, why = Entities.FindInSphere(Entities.Self().Position, 300)
	if not found then
		print("no search:", why)
		return
	end

	local tinted = 0
	for _, obj in ipairs(found) do
		if obj:IsA(Capability.Modeled) then
			local ok, reason = obj:SetColor(Color.FromBytes(255, 80, 80))
			if ok then tinted += 1 else print(obj.Name, reason) end
		end
	end
	Count.Value = tinted
end)
```

### What a chip sees and changes

- Which objects a chip sees is the host's choice. By default it sees its owner's objects, and the players.
- A chip changes only its owner's objects. Moving and healing players needs a library of its own, `PlayerControl`.
- Health never goes below 1: a chip does not kill.
- What a chip makes (props, holograms, emitters, looping sounds, the game's entities) belongs to its owner and goes when the chip stops.

### FluxWire parts

A chip drives another FluxWire part without a wire to its ports:

| Call | What it does |
|---|---|
| `part:SetInput("On", true)` | Sets an input by its name. Refused with `Failure.NoInput` for a part without that input, and while a wire feeds it: the wire wins |
| `part:Output("Count")` | Reads an output by its name. nil and a reason for a part without it |

A chip gets a part from a Link input, or without any wire from `Entities.Find(EntityType.Part)`, where a part's `Name` is its kind: `"Lamp"`, `"Button"`.

```lua
--@name All lamps on

local On = Chip.Input("On", PortType.Boolean)
local Lamps = Chip.Output("Lamps", PortType.Number)

On.Changed:Connect(function(on)
	local parts, why = Entities.Find(EntityType.Part)
	if not parts then
		print("no search:", why)
		return
	end

	local lamps = 0
	for _, part in ipairs(parts) do
		if part.Name == "Lamp" then
			lamps += 1
			part:SetInput("On", on)
		end
	end
	Lamps.Value = lamps
end)
```

### Screens, sounds and more

The [reference](reference/README.md) describes the other libraries in full. In short:

| Library | What it does |
|---|---|
| `Render` | Draws a picture of 512 × 384 units, x to the right and y down. `Render.Frame()` gives the picture, and `screen:Show(picture)` puts it on a Chip Screen. A `Render.Live` value moves a number or a text in the picture without sending the picture again |
| `Grid` | A grid of characters for a board, a table or a console. Its `Text` goes over one string output into a Text Screen |
| `Hologram`, `Mesh` | Models without a body, and shapes built from points for a hologram to show. A mesh takes 500 triangles |
| `Prop`, `Sent` | Props, and the game's own entities: a chair, an NPC, a vehicle, a weapon |
| `Particles` | Emitters of smoke, sparks or glow |
| `Sound` | Sounds played once or in a loop, at a place or on an object |
| `Chat`, `Server`, `Input` | The chat, the server's name and map, and the keys of the chip's owner |

![Chip Screens showing drawings made by chips](../../images/screens.jpg)

![A mesh built by a chip and shown by a hologram](../../images/mesh.jpg)

## What the host allows

The host switches each library for chips: for nobody, for admins, or for everyone. A trust level can give a single player more or less than that. These are the libraries and how they start out:

| Library | Covers | Starts as |
|---|---|---|
| `Library.Entities` | `Entities.Find`, `FindInSphere`, `Trace` and the events of `Entities` | Everyone |
| `Library.Players` | `Players.All`, `Owner`, `Find` and the events of `Players` | Everyone |
| `Library.Chat` | `Chat.Said` and `Chat.Tell` | Everyone |
| `Library.Server` | The server's name, map and player count | Everyone |
| `Library.Input` | The keys of the chip's owner | Everyone |
| `Library.Physics` | Moving, turning, freezing, tinting and removing the owner's objects | Everyone |
| `Library.Sound` | `Sound.Play`, `Sound.Loop` and what a sound's handle sets | Everyone |
| `Library.Prop` | `Prop.Create` | Admins |
| `Library.Hologram` | `Hologram.Create` and `Hologram.FromMesh` | Admins |
| `Library.Particles` | `Particles.Create` and what an emitter's handle sets | Admins |
| `Library.Sent` | `Sent.Create`, and `player:GiveWeapon` together with `Library.PlayerControl` | Admins |
| `Library.PlayerControl` | Moving and healing players, their armour and their weapons | Admins |

The reference in the editor shows how they are switched on the server you are on, under "What chips may do here".

### What a refusal looks like

A call that reaches into the world does not throw an error when it cannot do its work. It answers:

| Kind of call | When it works | When it is refused |
|---|---|---|
| A change, such as `prop:SetPosition(there)` | `true` | `false` and a `Failure` |
| A question, such as `Players.All()` or `Prop.Create(...)` | The answer | `nil` and a `Failure` |
| An event of a switched-off library | Fires | Never fires |

Always take both results and handle the refusal:

```lua
local crate, why = Prop.Create("models/citizen_props/crate01.vmdl", Entities.Self().Position + Vector3.Up * 80)
if not crate then
	-- Failure.NotAllowed, Failure.TooMany, Failure.NoModel or Failure.BadValue.
	print("no prop:", why.Name)
	return
end

local ok, reason = crate:SetColor(Color.Orange)
if not ok and reason == Failure.NotAllowed then print("this server does not let chips tint things") end
```

A `Failure` compares with `==`, and its `Name` is its text.

| Failure | Meaning |
|---|---|
| `Failure.NotAllowed` | The server, or the owner's trust level, does not let this chip do it |
| `Failure.Invalid` | No such object any more, or not one the chip may see or change |
| `Failure.NotPossible` | The thing has nothing this could change: health on a prop that cannot break, a push on what has no body |
| `Failure.BadValue` | A number that is none, or a value that cannot go where it was sent |
| `Failure.TooMany` | The owner's chips hold as many things as the server allows, or ask too fast |
| `Failure.NoModel` | No model under that path |
| `Failure.NoInput` | The part has no input of that name, or a wire feeds it |
| `Failure.NoOutput` | The part has no output of that name |
| `Failure.NotFound` | Nothing under that path: no sound, or no entity a chip may make |

`Chip.Allows(Library.Chat)` asks beforehand whether the server lets this chip use a library. When a chip first calls a switched-off library, its owner also reads that once in the chip's console.

## Errors, the step budget and limits

A chip's code can come to a halt in three ways. Each has its own answer.

| What happens | What it does | What to do |
|---|---|---|
| An error: a mistake in the code, or a call of `error(message)` | Stops the chip, with the message in its owner's console | `pcall(f, ...)` catches it: it returns true and the results, or false and the message |
| The chip runs out of steps or memory | Stops the chip. `pcall` does not catch this | Wait on the way: `task.wait()` |
| A refusal by the server | Nothing stops. The call returns nil or false, and a `Failure` | Check the result |

```lua
local Limit = Chip.Input("Limit", PortType.Number)
local Problem = Chip.Output("Problem", PortType.String)

local function checked(limit)
	if limit < 2 then error(`Limit must be 2 or more, not {limit}`) end
	return math.floor(limit)
end

Limit.Changed:Connect(function(value)
	local ok, result = pcall(checked, value)
	Problem.Value = if ok then "" else tostring(result)
end)
```

A chip that stopped says why in the console, and a red notice names the chip and the reason. Upload the script again to restart it.

### The step budget

A chip has a budget so that no script can stall the server. A statement costs one step, a call three more. The budget is an average: a chip may use so many steps a tick on average over 100 ticks, and a single tick may reach ten times that. Beyond it the chip stops.

Work too big for one tick takes a `task.wait()` now and then and goes on in the next tick:

```lua
local Total = Chip.Output("Total", PortType.Number)

local sum = 0
for i = 1, 2000 do
	sum += i
	if i % 100 == 0 then task.wait() end
end
Total.Value = sum
```

All chips of one player also share a budget, and so do all chips on the server. Over a player's budget, that player's heaviest chip stops. Over the server's budget, the heaviest chip of the player who uses most stops. The others go on.

### Limits

The host sets the first three. The numbers here are the ones a server starts with. The reference in the editor shows the numbers of the server you are on.

| Limit | Value |
|---|---|
| Steps a tick, on average over 100 ticks | 240 |
| Memory | 1,024 kB |
| Length of a script | 32 kB |
| Steps in a single tick | Ten times the average |
| Calls nested | 24 deep |
| Waits at once | 64 |
| Functions connected to one event | 128 |
| Characters in a string | 4,096 |
| Game events handled a tick | 4, with 16 waiting |
| Lines the console keeps | 300 |
| Screens a chip keeps pictures on | 8 |

## Where print goes

`print(...)` writes its arguments to the chip owner's console, with a tab between them. Nobody else sees it.

| Place | What shows there |
|---|---|
| The console in the chip editor | Everything your chips print, and the reason a chip stopped. Filter it by text or by chip, or show errors only |
| Your chat | The same lines, a few a second at most. Repeats stay in the console. Switch this off in the editor's options |
| A red notice | When one of your chips stops with an error, also while the editor is closed |

`Chat.Tell(text)` is different from `print`: it writes a line into the owner's chat with the chip's name in front, and it can be refused. It takes at most two lines a second.

<!-- picture to come: ![The console of the chip editor with printed lines and the reason a chip stopped](../../images/chip-editor-console.jpg) -->

> [!NOTE]
> A print in every round of a loop floods the console. Print when something changes.

## Where to go next

- [The language](language.md): what the chip's Lua has, what it lacks, and what differs from the Lua you may know.
- [Cookbook](cookbook.md): ten short scripts to copy and change.
- [Reference](reference/README.md): every library, function, event and enum.
- [Tools](../tools/README.md): the Chip tool, the Chip Screen tool and the others.
