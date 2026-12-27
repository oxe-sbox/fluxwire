# Vehicle

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A vehicle with wheels.

### `Vehicle.Driver`

Gives: `Character`

Who drives it, a player or an NPC, as a handle; nil while nobody does, or for a driver the chip may not see.

*Runs on the server; costs 4 steps.*

### `Vehicle.EngineOn`

Gives: `boolean`

Whether its engine runs: it does while someone drives.

*Runs on the server; costs 4 steps.*

### `Vehicle.ForwardSpeed`

Gives: `number`

How fast it rolls along its nose, in units a second; negative backwards.

*Runs on the server; costs 4 steps.*

### `Vehicle.Gear`

Gives: `number`

The gear it is in, as the game counts them.

*Runs on the server; costs 4 steps.*

### `Vehicle.Handbrake`

Gives: `boolean`

Whether the handbrake has its wheels locked.

*Runs on the server; costs 4 steps.*

### `Vehicle.IsOverturned`

Gives: `boolean`

Whether it lies on its roof.

*Runs on the server; costs 4 steps.*

### `Vehicle.Lights`

Gives: `Headlights`

How its headlights are switched; nil for a vehicle without any.

*Runs on the server; costs 4 steps.*

### `Vehicle:SetLights(lights: Headlights)`

Gives: `boolean`

Switches the headlights of a vehicle of the owner's: Headlights.Off, Low or High. The driver can switch them back. Failure.NotPossible for a vehicle without any.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*
