# Prop

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Props made by the chip. They belong to its owner and go when the chip stops. Admins only unless the server opens it.

### `Prop.Create(model: string, position: Vector3, [angles: Angles], [frozen: boolean])`

Gives: `Prop`

A prop of the model (a .vmdl path such as "models/dev/box.vmdl") at the position, as a handle; nil and why when it is refused.

*Runs on the server; needs `Library.Prop`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.NoModel`, `Failure.BadValue`.*

### `Prop:Break()`

Gives: `boolean`

Breaks a prop of the owner's into its pieces, as enough damage would; its handle is gone with it. Failure.NotPossible for a prop that cannot break, and for one that explodes: a chip sets off no explosion.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*
