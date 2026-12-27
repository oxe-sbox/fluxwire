# Chat

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

The server's chat: every chip hears it, and a chip speaks to its owner alone.

### `Chat.Said`

Event. Connect a handler: `Chat.Said:Connect( function( player, text ) ... end )`

An event when a player wrote in the chat.

| The handler gets | What it is |
|---|---|
| `player` | Who wrote. |
| `text` | What they wrote. |

*Runs on the server; needs `Library.Chat`.*

```lua
local Said = Chip.Output("Said", PortType.String)
Chat.Said:Connect(function(player, text)
	Said.Value = `{player.Name}: {text}`
end)
```

### `Chat.Tell(text)`

Gives: `boolean`

Writes a line into the chat of the chip's owner, with the chip's name in front; nobody else sees it. At most two lines a second: false and Failure.TooMany for one that came too soon, Failure.Invalid while the owner is not in the game.

*Runs on the server; needs `Library.Chat`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.Invalid`.*

```lua
local ok, why = Chat.Tell("the chip is running")
if not ok then print("not told:", why) end
```
