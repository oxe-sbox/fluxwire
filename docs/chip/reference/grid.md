# Grid

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A grid of characters to draw a board, a table or a console into. Its Text goes over one string output into a Text Screen: one wire for the whole picture.

### `Grid.Create(width: number, height: number, [fill: string])`

Gives: `Grid`

A grid of that many columns and rows, every cell the fill character, a blank if none is given. As text it may be as long as any string of a chip.

### `Grid:Fill([text: string])`

Puts the character into every cell; without one, the fill character the grid was made with.

### `Grid:Get(x: number, y: number)`

Gives: `string`

The character in that cell; nil outside the grid.

### `Grid:GetRow(y: number)`

Gives: `string`

Row y as a text; nil outside the grid.

### `Grid.Height`

Gives: `number`

How many rows it has.

### `Grid:RemoveRow(y: number)`

Takes row y out: the rows above it move down by one and the top row is the fill character, as when a line of a falling-blocks game is cleared. A row outside the grid changes nothing.

### `Grid:Set(x: number, y: number, text: string)`

Writes the text into row y from column x to the right; both count from 1, the first row is the top one. What falls outside the grid is cut off.

### `Grid:SetRow(y: number, text: string)`

Makes row y the text: cut at the grid's width, and what the text does not reach is the fill character. A row outside the grid is not written.

### `Grid.Text`

Gives: `string`

The whole grid as one text, each row on a line of its own: assign it to a string output wired to a Text Screen's Text.

### `Grid.Width`

Gives: `number`

How many columns it has.
