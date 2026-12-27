# Explosion

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Explosion.Attacker`

Gives: `Entity`

Who is credited with it; nil when nobody is, or when the chip may not see them.

*Runs on the server.*

### `Explosion.Damage`

Gives: `number`

The damage at its middle.

*Runs on the server.*

### `Explosion.Position`

Gives: `Vector3`

Where it went off.

*Runs on the server.*

### `Explosion.Radius`

Gives: `number`

How far the blast reaches.

*Runs on the server.*

### `Explosion.Source`

Gives: `Entity`

What blew up: the dynamite, the grenade, the rocket. It is mostly gone by the time the handler runs: ask its IsValid before reading it. nil when nothing is named.

*Runs on the server.*
