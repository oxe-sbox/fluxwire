# Emitter

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A source of particles, made by Particles.Create: smoke, sparks, glowing dots. It has no model and no body.

### `Emitter.Additive`

Gives: `boolean`

Whether its particles add their light to what is behind them.

*Runs on the server; costs 4 steps.*

### `Emitter:Burst(count: number)`

Gives: `boolean`

Sends out that many particles at once, up to 100, whatever the rate is: with a rate of 0 an emitter only bursts.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter.Gravity`

Gives: `Vector3`

The force that pulls on every particle, as a vector.

*Runs on the server; costs 4 steps.*

### `Emitter.Lifetime`

Gives: `number`

How many seconds a particle lives; it fades out over them.

*Runs on the server; costs 4 steps.*

### `Emitter.Radius`

Gives: `number`

How far from the emitter a particle may appear, in units.

*Runs on the server; costs 4 steps.*

### `Emitter.Rate`

Gives: `number`

How many particles it sends out a second.

*Runs on the server; costs 4 steps.*

### `Emitter:SetAdditive(additive: boolean)`

Gives: `boolean`

Lets particles add their light to what is behind them, so many of them glow brighter: fire and sparks. Off, they cover it: smoke.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetGravity(force: Vector3)`

Gives: `boolean`

A force that pulls on every particle: Vector3( 0, 0, -300 ) lets them fall, Vector3( 0, 0, 50 ) rise like smoke. Up to 2000 along each axis.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetLifetime(seconds: number)`

Gives: `boolean`

How many seconds a particle lives, from 0.1 to 10. It fades out over them.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetRadius(units: number)`

Gives: `boolean`

Particles appear anywhere inside a ball of this radius around the emitter, from 0 to 256 units.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetRate(perSecond: number)`

Gives: `boolean`

How many particles it sends out a second, from 0 (none) to 100.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetSize(units: number)`

Gives: `boolean`

How large a particle is, from 0.5 to 64 units.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetSpeed(unitsPerSecond: number)`

Gives: `boolean`

How fast a particle leaves, away from the emitter in every direction, from 0 to 1000 units a second.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetTexture(texture: ParticleTexture)`

Gives: `boolean`

What one particle looks like: ParticleTexture.Glow, Dot, Smoke or Spark.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter:SetTint(color: Color)`

Gives: `boolean`

Colours its particles: Color.Orange, or Color.Red:WithAlpha( 0.5 ) for half-clear ones.

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Emitter.Size`

Gives: `number`

How large a particle is, in units.

*Runs on the server; costs 4 steps.*

### `Emitter.Speed`

Gives: `number`

How fast a particle leaves the emitter, in units a second.

*Runs on the server; costs 4 steps.*

### `Emitter.Texture`

Gives: `ParticleTexture`

What one particle looks like.

*Runs on the server; costs 4 steps.*

### `Emitter.Tint`

Gives: `Color`

The colour of its particles.

*Runs on the server; costs 4 steps.*
