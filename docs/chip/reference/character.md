# Character

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

What a player and an NPC share: eyes, health, a body that walks. Nothing is only a Character.

### `Character.AimDirection`

Gives: `Vector3`

Where it looks, as a direction.

*Runs on the server; costs 4 steps.*

### `Character.EyePosition`

Gives: `Vector3`

Where its eyes are.

*Runs on the server; costs 4 steps.*

### `Character.IsOnGround`

Gives: `boolean`

Whether it stands on something: false while it jumps, falls or flies.

*Runs on the server; costs 4 steps.*

### `Character:LeaveSeat()`

Gives: `boolean`

Makes it stand up from what it sits in. An NPC of the owner's: the Physics library; a player: PlayerControl. Failure.NotPossible while it stands. To put someone out of a seat of your own, use the seat's Eject.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Character.Seat`

Gives: `Entity`

What it sits in, a chair or a vehicle, as a handle; nil while it stands, or for a seat the chip may not see.

*Runs on the server; costs 4 steps.*

### `Character.Weapon`

Gives: `string`

The weapon it holds, by the name the game's files have for it: "physgun", "toolgun", "usp". nil with empty hands.

*Runs on the server; costs 4 steps.*
