# Screen

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A Chip Screen: the part a chip shows its pictures on and that tells it where a player touches.

### `Screen.Released`

Event. Connect a handler: `Screen.Released:Connect( function( player ) ... end )`

An event when the player who touched this screen lets go.

| The handler gets | What it is |
|---|---|
| `player` | Who let go; nil when the chip may not see players. |

*Runs on the server; costs 4 steps.*

### `Screen.Touched`

Event. Connect a handler: `Screen.Touched:Connect( function( x, y, player ) ... end )`

An event when a player touches this screen: looks at it and presses the use key.

| The handler gets | What it is |
|---|---|
| `x` | Where, in units of the canvas from its left edge. |
| `y` | Where, from its top edge. |
| `player` | Who touched; nil when the chip may not see players. |

*Runs on the server; costs 4 steps.*

### `Screen.Height`

Gives: `number`

The canvas's height in units: 384.

*Runs on the server; costs 4 steps.*

### `Screen:Show(picture: Picture)`

Gives: `boolean`

Puts a picture on the screen, for every player. Only what changed against the picture before it crosses the network, and what in it follows a live value moves without being shown again. The screen must be the owner's; a chip keeps pictures on 8 screens at most. The picture goes when the chip stops.

*Runs on the server; costs 10 steps; can refuse with `Failure.Invalid`, `Failure.BadValue`, `Failure.TooMany`.*

### `Screen.Toucher`

Gives: `Player`

Who touches the screen right now; nil while nobody does, or when the chip may not see players.

*Runs on the server; costs 4 steps.*

### `Screen.Touching`

Gives: `boolean`

Whether a player holds the use key on the screen right now.

*Runs on the server; costs 4 steps.*

### `Screen.TouchX`

Gives: `number`

Where the screen was last touched, in units of the canvas from its left edge.

*Runs on the server; costs 4 steps.*

### `Screen.TouchY`

Gives: `number`

Where the screen was last touched, from its top edge.

*Runs on the server; costs 4 steps.*

### `Screen.Width`

Gives: `number`

The canvas's width in units: 512.

*Runs on the server; costs 4 steps.*
