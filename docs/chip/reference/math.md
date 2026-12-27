# math

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Numbers: Lua's functions, in radians, plus clamp, lerp and round.

### `math.abs(x: number)`

Gives: `number`

The number without its sign.

### `math.acos(x: number)`

Gives: `number`

The angle, in radians, whose cosine is x.

### `math.asin(x: number)`

Gives: `number`

The angle, in radians, whose sine is x.

### `math.atan(x: number)`

Gives: `number`

The angle, in radians, whose tangent is x.

### `math.ceil(x: number)`

Gives: `number`

Rounds up to a whole number.

### `math.clamp(x: number, low: number, high: number)`

Gives: `number`

x, but not below low and not above high.

### `math.cos(radians: number)`

Gives: `number`

The cosine of an angle in radians.

### `math.deg(radians: number)`

Gives: `number`

Radians as degrees.

### `math.exp(x: number)`

Gives: `number`

e to the power of x.

### `math.floor(x: number)`

Gives: `number`

Rounds down to a whole number.

### `math.fmod(x: number, y: number)`

Gives: `number`

The remainder of x / y with the sign of x.

### `math.huge`

Gives: `number`

Infinity: larger than every number.

### `math.lerp(from: number, to: number, fraction: number)`

Gives: `number`

The value between from and to: a fraction of 0 gives from, 1 gives to.

### `math.log(x: number)`

Gives: `number`

The natural logarithm.

### `math.max(x: number, ...)`

Gives: `number`

The largest of its arguments.

### `math.min(x: number, ...)`

Gives: `number`

The smallest of its arguments.

### `math.pi`

Gives: `number`

3.14159…

### `math.rad(degrees: number)`

Gives: `number`

Degrees as radians.

### `math.random(m: number, n: number)`

Gives: `number`

Without arguments a number from 0 up to 1; random( m ) a whole number 1 … m; random( m, n ) one from m … n.

### `math.round(x: number, [decimals: number])`

Gives: `number`

Rounds to the nearest whole number, or to that many decimals (0 to 15); a half goes away from zero.

### `math.sin(radians: number)`

Gives: `number`

The sine of an angle in radians.

### `math.sqrt(x: number)`

Gives: `number`

The square root.

### `math.tan(radians: number)`

Gives: `number`

The tangent of an angle in radians.
