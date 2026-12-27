# Color

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Color.Black`

Gives: `Color`

0 0 0.

### `Color.Blue`

Gives: `Color`

0 0 1.

### `Color.Cyan`

Gives: `Color`

0 1 1.

### `Color.FromBytes(r: number, g: number, b: number, [a: number])`

Gives: `Color`

A colour from parts of 0 to 255, as most colour pickers give them; a is 255 by default.

### `Color.FromHsv(hue: number, saturation: number, value: number, [a: number])`

Gives: `Color`

A colour from its hue in degrees (0 red, 120 green, 240 blue, and round again), how strong it is and how bright, both from 0 to 1, as the game's ColorHsv; a is 1 by default. A hue that grows a little in every Chip.Every runs through the rainbow.

### `Color.Gray`

Gives: `Color`

0.5 0.5 0.5.

### `Color.Green`

Gives: `Color`

0 1 0.

### `Color.Lerp(a: Color, b: Color, t: number)`

Gives: `Color`

The colour a fraction t of the way from a to b; t is kept within 0 … 1.

### `Color.Magenta`

Gives: `Color`

1 0 1.

### `Color.Orange`

Gives: `Color`

1 0.6 0.

### `Color.Red`

Gives: `Color`

1 0 0.

### `Color.Transparent`

Gives: `Color`

Black that covers nothing: 0 0 0 0.

### `Color.White`

Gives: `Color`

1 1 1.

### `Color.Yellow`

Gives: `Color`

1 1 0.

### `Color.a`

Gives: `number`

How opaque, 0 to 1.

### `Color.b`

Gives: `number`

Blue, 0 to 1.

### `Color:Darken(fraction: number)`

Gives: `Color`

The colour darker by a fraction: 0.5 halves red, green and blue.

### `Color.g`

Gives: `number`

Green, 0 to 1.

### `Color.Hex`

Gives: `string`

The colour as "#RRGGBB", with two more digits when it is not fully opaque.

### `Color:Lighten(fraction: number)`

Gives: `Color`

The colour brighter by a fraction: 0.5 makes each of red, green and blue half as large again.

### `Color.r`

Gives: `number`

Red, 0 to 1; also g, b and a.

### `Color:WithAlpha(a: number)`

Gives: `Color`

The same colour, as opaque as a says.
