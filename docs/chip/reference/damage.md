# Damage

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Damage.Attacker`

Gives: `Entity`

Who did it: usually a player or an NPC. nil when nobody did, or when the chip may not see them.

*Runs on the server.*

### `Damage.Damage`

Gives: `number`

How much damage got through.

*Runs on the server.*

### `Damage:HasTag(tag: DamageTag)`

Gives: `boolean`

Whether the hit is of that kind: a bullet, a fall, a hit to the head.

*Runs on the server.*

### `Damage.IsExplosion`

Gives: `boolean`

Whether an explosion did it.

*Runs on the server.*

### `Damage.Origin`

Gives: `Vector3`

Where the damage came from: a shooter's eyes, the middle of an explosion.

*Runs on the server.*

### `Damage.Position`

Gives: `Vector3`

Where the hit landed on what it hurt.

*Runs on the server.*

### `Damage.Weapon`

Gives: `Entity`

What did the damage: a weapon, a vehicle, a prop. nil without one.

*Runs on the server.*
