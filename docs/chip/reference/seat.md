# Seat

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A capability: someone can sit in it. A vehicle is one, and so is a chair.

### `Seat:Eject()`

Gives: `boolean`

Puts everyone out of a seat of the owner's, players and NPCs: the seat is yours, so it needs no PlayerControl. Failure.NotPossible while it is empty.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

```lua
-- Nobody but me drives my buggy.
local Buggy = Chip.Input("Buggy", PortType.Entity)
Chip.Every(0.5, function()
	local car = Buggy.Value
	if car and car:IsA(Capability.Seat) and car.IsOccupied and car.Occupant ~= Players.Owner() then car:Eject() end
end)
```

### `Seat.IsOccupied`

Gives: `boolean`

Whether someone sits in it, a player or an NPC.

*Runs on the server; costs 4 steps.*

### `Seat.Occupant`

Gives: `Character`

Who sits in it, as a handle; nil while it is empty, or for someone the chip may not see. In a thing with several seats, the first that is taken.

*Runs on the server; costs 4 steps.*
