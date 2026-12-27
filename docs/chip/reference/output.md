# Output

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Output.Name`

Gives: `string`

The output's name.

```lua
local Sum = Chip.Output("Sum", PortType.Number)
print(Sum.Name, "sends", Sum.Value)
```

### `Output:Pulse()`

Fires a trigger output once.

*Only on a trigger.*

```lua
local Fire = Chip.Output("Fire", PortType.Trigger)
Chip.Every(2, function()
	Fire:Pulse()
end)
```

### `Output.Value`

What the output sends: assign to it, and it goes out once, at the end of the run. A trigger output has no value to set: call Pulse.

```lua
local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)
Out.Value = A.Value + 1
```
