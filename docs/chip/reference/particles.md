# Particles

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Particle emitters made by the chip: smoke, sparks, glowing dots. Every player sees them, and they go when the chip stops. Admins only unless the server opens it.

### `Particles.Create(position: Vector3)`

Gives: `Emitter`

An emitter at the position, as a handle; nil and why when it is refused. It starts as a slow white glow; its handle sets what it sends out (SetRate, SetLifetime, SetSize, SetSpeed, SetRadius, SetGravity, SetTint, SetTexture, SetAdditive, Burst), and moves and removes it as any object of the chip's (SetPosition and Remove, with the Physics library).

*Runs on the server; needs `Library.Particles`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.BadValue`.*
