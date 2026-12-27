# Chip

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

The chip itself: Inputs and Outputs declare its ports, Every runs a function on a beat, Tick, Used and Removed are its own events.

### `Chip.Removed`

Event. Connect a handler: `Chip.Removed:Connect( function(  ) ... end )`

An event when the chip is being removed: a short last run, up to its first wait.

```lua
Chip.Removed:Connect(function()
	print("the chip is being removed")
end)
```

### `Chip.Tick`

Event. Connect a handler: `Chip.Tick:Connect( function( seconds ) ... end )`

An event every tick. A chip that listens never rests, and every tick costs steps before the handler's first line: a task that waits is cheaper.

| The handler gets | What it is |
|---|---|
| `seconds` | The seconds since the last tick. |

```lua
local Time = Chip.Output("Time", PortType.Number)
Chip.Tick:Connect(function(seconds)
	Time.Value += seconds
end)
```

### `Chip.Used`

Event. Connect a handler: `Chip.Used:Connect( function( player ) ... end )`

An event when someone pressed the use key on the chip. Only a chip that listens takes the key.

| The handler gets | What it is |
|---|---|
| `player` | Who pressed; nil when the chip may not see them. |

```lua
local Presses = Chip.Output("Presses", PortType.Number)
Chip.Used:Connect(function(player)
	Presses.Value += 1
	print(player and player.Name or "someone", "pressed the chip")
end)
```

### `Chip.ActiveWhile(input: Input)`

Makes a boolean input the chip's switch. While it is false, the events of the other inputs, Chip.Every, Chip.Tick and the game's events do not run; values are still read, and the switch's own events still run.

```lua
local On = Chip.Input("On", PortType.Boolean)
local Beats = Chip.Output("Beats", PortType.Number)
Chip.ActiveWhile(On)
Chip.Every(0.5, function()
	Beats.Value += 1
end)
```

### `Chip.Allows(library: Library)`

Gives: `boolean`

Whether this server lets the chip use a library: Chip.Allows( Library.Physics ).

### `Chip.Every(seconds: number, function: function)`

Gives: `Connection`

Runs the function every so many seconds, with the seconds that really passed, at most once a tick. A function that waits holds the next turn up. Gives a connection: Disconnect ends it.

```lua
local Seconds = Chip.Output("Seconds", PortType.Number)
Chip.Every(1, function()
	Seconds.Value += 1
end)
```

### `Chip.Input(name: string, [type: PortType])`

Gives: `Input`

Declares an input and gives it back as a port. At the top level of the script, not inside a function, a loop or an if, with the name and the type written out, Chip.Input( "Speed", PortType.Number ): the game reads a chip's ports from the text, without running it. Names start with an upper-case letter; without a type it is a number.

```lua
local Speed = Chip.Input("Speed", PortType.Number)
local Double = Chip.Output("Double", PortType.Number)
Speed.Changed:Connect(function(value)
	Double.Value = value * 2
end)
```

### `Chip.Inputs(ports: table)`

Gives: `Inputs`

Declares several inputs at once, each a name with its type, in the order written: Chip.Inputs { Speed = PortType.Number, Go = PortType.Boolean }. Gives a table of the ports by their names.

```lua
local In = Chip.Inputs { Go = PortType.Boolean, Speed = PortType.Number }
local Out = Chip.Outputs { Power = PortType.Number }
In.Go.Changed:Connect(function(go)
	Out.Power.Value = go and In.Speed.Value or 0
end)
```

### `Chip.Output(name: string, [type: PortType])`

Gives: `Output`

Declares an output and gives it back as a port, at the top level and written out as an input is. Write it with port.Value = …; it goes out once, at the end of the run.

```lua
local Ready = Chip.Output("Ready", PortType.Boolean)
Ready.Value = true
```

### `Chip.Outputs(ports: table)`

Gives: `Outputs`

Declares several outputs at once, as Chip.Inputs does, and gives a table of the ports by their names.

```lua
local Out = Chip.Outputs { Count = PortType.Number, Text = PortType.String }
Out.Count.Value = 3
Out.Text.Value = "three"
```
