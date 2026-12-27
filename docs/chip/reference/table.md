# table

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Tables as lists: insert, remove, sort, concat, unpack, and count and copy.

### `table.concat(t: table, separator: string, i: number, j: number)`

Gives: `string`

The texts and numbers t[i] … t[j] joined into one text.

### `table.copy(t: table)`

A new table with the same keys and values. Tables inside are shared, not copied.

### `table.count(t: table)`

Gives: `number`

How many keys hold a value — all of them, not only 1 … #t.

### `table.insert(t: table, position, value)`

Adds a value at the end, or at a position, moving the rest up: insert( t, value ) or insert( t, position, value ).

### `table.remove(t: table, position: number)`

Takes out and returns the last value, or the one at a position, closing the gap.

### `table.sort(t: table, before: function)`

Sorts t[1] … t[#t]: by <, or by a function before( a, b ) that says whether a belongs before b.

### `table.unpack(t: table, from: number, to: number)`

The same as unpack.
