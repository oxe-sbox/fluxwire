# Physical

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A capability: it has a body with a mass that can be frozen. What has a body can be pushed too.

### `Physical.AngularDamping`

Gives: `number`

How strongly its turning is slowed: 0 not at all.

*Runs on the server; costs 4 steps.*

### `Physical.AngularVelocity`

Gives: `Vector3`

How fast it turns: degrees a second around each axis of the world.

*Runs on the server; costs 4 steps.*

### `Physical:ApplyImpulse(impulse: Vector3, [position: Vector3])`

Gives: `boolean`

A push on an object of the owner's that its mass resists: the impulse is mass times the speed it gives, so the same push moves a heavy thing less. With a position, a point of the world, it pushes there and turns the thing too, as a thruster off its centre does. AddVelocity is the push that asks no mass.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Physical.Frozen`

Gives: `boolean`

Whether its physics hold it in place.

*Runs on the server; costs 4 steps.*

### `Physical.GravityScale`

Gives: `number`

How much of the world's gravity pulls on it: 1 as usual, 0.5 half, -1 upwards.

*Runs on the server; costs 4 steps.*

### `Physical.HasGravity`

Gives: `boolean`

Whether gravity pulls on it.

*Runs on the server; costs 4 steps.*

### `Physical.LinearDamping`

Gives: `number`

How strongly its movement is slowed, as if through thick air: 0 not at all.

*Runs on the server; costs 4 steps.*

### `Physical.Mass`

Gives: `number`

Its mass in kg; nil for one that has no body after all.

*Runs on the server; costs 4 steps.*

### `Physical:SetAngularVelocity(velocity: Vector3)`

Gives: `boolean`

Sets how fast an object of the owner's turns, in degrees a second around each axis of the world: Vector3( 0, 0, 90 ) turns it a quarter to the left every second.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Physical:SetDamping(linear: number, [angular: number])`

Gives: `boolean`

Sets how strongly the movement and the turning of an object of the owner's are slowed, each from 0 to 100; without the second number the turning keeps its own. A thing that hovers comes to rest with it.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Physical:SetFrozen(frozen: boolean)`

Gives: `boolean`

Holds an object of the owner's in place, or lets it go; Failure.NotPossible for one that has no body after all.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Physical:SetGravityScale(scale: number)`

Gives: `boolean`

Sets how much of the world's gravity pulls on an object of the owner's, from -10 to 10. It counts only while HasGravity is true.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*

### `Physical:SetHasGravity(gravity: boolean)`

Gives: `boolean`

Lets gravity pull on an object of the owner's, or not: without it a thing floats where a push left it.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Physical:SetMass(kg: number)`

Gives: `boolean`

Sets the mass of an object of the owner's, from 0.001 to 50000 kg; 0 gives it the mass its model has.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`, `Failure.BadValue`.*
