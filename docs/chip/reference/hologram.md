# Hologram

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Models without physics, made by the chip; they go when it stops. Admins only unless the server opens it.

### `Hologram.Create(model: string, position: Vector3, [angles: Angles], [scale: Vector3])`

Gives: `Hologram`

A hologram of the model at the position, as a handle; nil and why when it is refused. The handle moves, turns, scales, tints and removes it (SetPosition, SetAngles, SetScale, SetColor, Remove, with the Physics library); it has no body, so nothing pushes or freezes it.

*Runs on the server; needs `Library.Hologram`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.NoModel`, `Failure.BadValue`.*

### `Hologram.FromMesh(mesh: Mesh, position: Vector3, [angles: Angles], [scale: Vector3])`

Gives: `Hologram`

A hologram of a mesh the script built with Mesh.Create, at the position; nil and why when it is refused. It is a hologram as any other, counted with them, except that it has no model to name and SetMesh gives it another mesh. A larger mesh costs more steps: one for every 16 corners.

*Runs on the server; needs `Library.Hologram`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.BadValue`.*

### `Hologram.Scale`

Gives: `Vector3`

How large it is drawn along each of its axes; 1 1 1 is the model's own size.

*Runs on the server; costs 4 steps.*

### `Hologram:SetMesh(mesh: Mesh)`

Gives: `boolean`

Gives a hologram that was made of a mesh another one, for every player. Failure.NotPossible on a hologram of a model. A larger mesh costs more steps: one for every 16 corners.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Hologram:SetScale(scale: Vector3)`

Gives: `boolean`

Draws it larger or smaller along each of its axes, up to 50 times the model's size.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*
