# Live

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Live:Cos([scale: number], [offset: number])`

The cosine of the value (radians) times scale plus offset.

### `Live:Glide(to: number, seconds: number, [from: number])`

Sends the number on its way: every player's screen moves it there by itself, frame by frame, and the chip spends nothing meanwhile. Starts where it is, or at from.

### `Live:Map([scale: number], [offset: number])`

The value times scale plus offset, for a draw call: live:Map( 200, 24 ) is a position that follows it.

### `Live:Sin([scale: number], [offset: number])`

The sine of the value (radians) times scale plus offset; with Cos, a point on a circle.

### `Live.Value`

What it holds; assign to change it. While it glides, where it will end.
