# Damageable

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A capability: it has health.

### `Damageable.Health`

Gives: `number`

Its health; nil for a prop that cannot break.

*Runs on the server; costs 4 steps.*

### `Damageable.MaxHealth`

Gives: `number`

Its highest health; nil for a prop.

*Runs on the server; costs 4 steps.*

### `Damageable:SetHealth(health: number)`

Gives: `boolean`

Sets its health, 1 at least: a chip never kills. An NPC or a prop of the owner's: the Physics library; a player: PlayerControl. A player and an NPC take no more than their MaxHealth. Failure.NotPossible for a prop that cannot break.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*
