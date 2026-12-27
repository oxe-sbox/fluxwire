# Connection

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Connection.Connected`

Gives: `boolean`

Whether its function still runs.

### `Connection:Disconnect()`

Its function runs no more.

```lua
local Click = Chip.Input("Click", PortType.Trigger)
local First = Chip.Output("First", PortType.Boolean)
local listening
listening = Click.Changed:Connect(function()
	First.Value = true
	listening:Disconnect()
end)
```
