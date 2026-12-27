# Player

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A player on the server.

### `Player.Armor`

Gives: `number`

The player's armor.

*Runs on the server; costs 4 steps.*

### `Player.Deaths`

Gives: `number`

The player's deaths on the scoreboard.

*Runs on the server; costs 4 steps.*

### `Player:GiveWeapon(path: string)`

Gives: `boolean`

Gives the player a weapon, by the path of its entity ("weapons/physgun/physgun.sent"), as the spawn menu does: one they already carry becomes its ammunition. Failure.NotPossible for an entity that is no weapon.

*Runs on the server; needs `Library.Sent`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotFound`, `Failure.NotPossible`, `Failure.TooMany`.*

### `Player.IsAdmin`

Gives: `boolean`

Whether the player is an admin of the server.

*Runs on the server; costs 4 steps.*

### `Player.IsDucking`

Gives: `boolean`

Whether the player ducks.

*Runs on the server; costs 4 steps.*

### `Player.IsNoclipping`

Gives: `boolean`

Whether the player flies through walls with noclip.

*Runs on the server; costs 4 steps.*

### `Player.Kills`

Gives: `number`

The player's kills on the scoreboard.

*Runs on the server; costs 4 steps.*

### `Player.Ping`

Gives: `number`

The player's ping in milliseconds.

*Runs on the server; costs 4 steps.*

### `Player:SelectWeapon(name: string)`

Gives: `boolean`

Has the player take out a weapon they carry, by its name as Weapons lists it. Failure.NotFound for one they do not carry. The game may still hold the old one, in a seat that allows no weapons.

*Runs on the server; needs `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotFound`, `Failure.NotPossible`.*

### `Player:SetArmor(armor: number)`

Gives: `boolean`

Sets the player's armor, from 0 to the most the game lets them carry.

*Runs on the server; needs `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Player.SteamId`

Gives: `string`

The player's Steam id, as text.

*Runs on the server; costs 4 steps.*

### `Player.Weapons`

Gives: `string[]`

The weapons the player carries, by the names the game's files have for them, in the order of their slots.

*Runs on the server; costs 4 steps.*
