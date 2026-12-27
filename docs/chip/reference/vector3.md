# Vector3

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Vector3.Backward`

Gives: `Vector3`

-1 0 0.

### `Vector3.Cross(a: Vector3, b: Vector3)`

Gives: `Vector3`

The cross product: a vector at right angles to both.

### `Vector3.Down`

Gives: `Vector3`

0 0 -1.

### `Vector3.Forward`

Gives: `Vector3`

1 0 0: the engine's forward.

### `Vector3.Left`

Gives: `Vector3`

0 1 0.

### `Vector3.Lerp(a: Vector3, b: Vector3, t: number)`

Gives: `Vector3`

The point a fraction t of the way from a to b; t is kept within 0 … 1.

### `Vector3.One`

Gives: `Vector3`

1 1 1.

### `Vector3.Right`

Gives: `Vector3`

0 -1 0: right is minus y, as the engine's axes are.

### `Vector3.Up`

Gives: `Vector3`

0 0 1.

### `Vector3.Zero`

Gives: `Vector3`

0 0 0.

### `Vector3:ClampLength(max: number)`

Gives: `Vector3`

The same vector, shortened to max if it is longer.

### `Vector3:Distance(other: Vector3)`

Gives: `number`

The distance to another vector.

### `Vector3:DistanceSquared(other: Vector3)`

Gives: `number`

The distance squared.

### `Vector3:Dot(other: Vector3)`

Gives: `number`

The dot product.

### `Vector3.IsNearZeroLength`

Gives: `boolean`

Whether it is too short to have a direction.

### `Vector3.Length`

Gives: `number`

The vector's length.

### `Vector3.LengthSquared`

Gives: `number`

The length squared; cheaper when only comparing.

### `Vector3.Normal`

Gives: `Vector3`

A vector of length 1 in the same direction; a vector too short to have one comes back as it is.

### `Vector3:WithX(x: number)`

Gives: `Vector3`

The same vector with another x; also WithY, WithZ.

### `Vector3:WithY(y: number)`

Gives: `Vector3`

The same vector with another y.

### `Vector3:WithZ(z: number)`

Gives: `Vector3`

The same vector with another z.

### `Vector3.x`

Gives: `number`

The x part; also y and z.

### `Vector3.y`

Gives: `number`

The y part.

### `Vector3.z`

Gives: `number`

The z part.
