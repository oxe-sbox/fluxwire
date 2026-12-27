# Angles

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Angles.Zero`

Gives: `Angles`

0 0 0: no turn.

### `Angles:AsVector3()`

Gives: `Vector3`

Pitch, yaw and roll as the x, y and z of a vector: what a Vector3 port or a gate takes.

### `Angles.Forward`

Gives: `Vector3`

The direction these angles look in, of length 1.

### `Angles.pitch`

Gives: `number`

Looking up or down, in degrees; down is positive.

### `Angles.Right`

Gives: `Vector3`

The direction to the right of these angles, of length 1; roll tilts it.

### `Angles.roll`

Gives: `number`

The tilt to the side, in degrees.

### `Angles.Up`

Gives: `Vector3`

The direction above these angles, of length 1: e.Position + e.Angles.Up * 50 is 50 units over a thing's own top, however it is turned.

### `Angles:WithPitch(pitch: number)`

Gives: `Angles`

The same angles with another pitch; also WithYaw, WithRoll.

### `Angles:WithRoll(roll: number)`

Gives: `Angles`

The same angles with another roll.

### `Angles:WithYaw(yaw: number)`

Gives: `Angles`

The same angles with another yaw.

### `Angles.yaw`

Gives: `number`

The turn to the left or right, in degrees; left is positive.
