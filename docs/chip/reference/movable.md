# Movable

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A capability: it has a speed, and a push changes it.

### `Movable:AddVelocity(velocity: Vector3)`

Gives: `boolean`

Adds to how fast it moves, a push.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Movable:SetVelocity(velocity: Vector3)`

Gives: `boolean`

Sets how fast it moves. Own objects and NPCs: the Physics library; players: PlayerControl. An NPC is thrown: it flies with that speed until it lands. Failure.NotPossible for one that has no body after all.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Movable.Velocity`

Gives: `Vector3`

How fast it moves, as a vector.

*Runs on the server; costs 4 steps.*
