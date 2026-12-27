# Input

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

The keys of the chip's owner, by the game's actions: InputAction.Forward, InputAction.Jump, InputAction.Attack1 and the others of that enum.

### `Input.KeyPressed`

Event. Connect a handler: `Input.KeyPressed:Connect( function( action ) ... end )`

An event when the chip's owner pressed one of the actions' keys.

| The handler gets | What it is |
|---|---|
| `action` | The action, as Input.IsDown takes it. |

*Runs on the server; needs `Library.Input`.*

### `Input.KeyReleased`

Event. Connect a handler: `Input.KeyReleased:Connect( function( action ) ... end )`

An event when the chip's owner let one of the actions' keys go.

| The handler gets | What it is |
|---|---|
| `action` | The action, as Input.IsDown takes it. |

*Runs on the server; needs `Library.Input`.*

### `Input.Changed`

Event. Connect a handler: `Input.Changed:Connect( function( value ) ... end )`

An event whenever the input changes or is pulsed.

| The handler gets | What it is |
|---|---|
| `value` | The new value, of the port's type. |

```lua
local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)
A.Changed:Connect(function(value)
	Out.Value = value * 2
end)
```

### `Input.Pressed`

Event. Connect a handler: `Input.Pressed:Connect( function(  ) ... end )`

A boolean input's event: when it becomes true.

*Only on a boolean.*

```lua
local Button = Chip.Input("Button", PortType.Boolean)
local Presses = Chip.Output("Presses", PortType.Number)
Button.Pressed:Connect(function()
	Presses.Value += 1
end)
```

### `Input.Released`

Event. Connect a handler: `Input.Released:Connect( function(  ) ... end )`

A boolean input's event: when it becomes false.

*Only on a boolean.*

```lua
local Button = Chip.Input("Button", PortType.Boolean)
local Held = Chip.Output("Held", PortType.Boolean)
Button.Pressed:Connect(function() Held.Value = true end)
Button.Released:Connect(function() Held.Value = false end)
```

### `Input.IsDown(action: InputAction)`

Gives: `boolean`

Whether the chip's owner holds that action's key right now.

*Runs on the server; needs `Library.Input`; costs 4 steps; can refuse with `Failure.NotAllowed`.*

### `Input.Name`

Gives: `string`

The input's name.

```lua
local Speed = Chip.Input("Speed", PortType.Number)
print(Speed.Name, "is", Speed.Value)
```

### `Input.Value`

What arrives, of the port's type. With no wire to it: 0, false, "", a zero vector, an empty table, or nil for an entity.

```lua
local A = Chip.Input("A", PortType.Number)
local Out = Chip.Output("Out", PortType.Number)
Out.Value = A.Value + 1
```
