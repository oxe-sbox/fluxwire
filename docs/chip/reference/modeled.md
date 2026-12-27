# Modeled

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A capability: it shows a model, which can be tinted.

### `Modeled.Color`

Gives: `Color`

The tint of its model; white for one nobody tinted.

*Runs on the server; costs 4 steps.*

### `Modeled.Model`

Gives: `string`

The model's path.

*Runs on the server; costs 4 steps.*

### `Modeled:SetColor(color: Color)`

Gives: `boolean`

Tints an object of the owner's: Color.Red, or Color.FromBytes( 255, 128, 0 ).

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*
