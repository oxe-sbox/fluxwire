# Random

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

### `Random:Clone()`

Gives: `Random`

A second generator that draws from here on what this one will draw.

### `Random:Float([min: number], [max: number])`

Gives: `number`

A number from 0 up to 1; Float( max ) one from 0 up to max, Float( min, max ) one from min up to max.

### `Random:FromList(list: table)`

Gives: `any`

One of a list's items, each as likely as the other; nil for an empty list.

### `Random:Gaussian([mean: number], [deviation: number])`

Gives: `number`

A number around mean (0 by default), most of them within deviation (1 by default) of it: the bell curve, for a spread that looks natural.

### `Random:Int([min: number], max: number)`

Gives: `number`

A whole number from min to max, both included; Int( max ) one from 0 to max.

### `Random:Shuffle(list: table)`

Puts a list's items into a random order, in the list itself. Costs a step an item.

*Costs 2 steps.*

### `Random:VectorInCube([extents: number])`

Gives: `Vector3`

A point somewhere inside a cube around 0 0 0 that reaches extents along each axis; 1 by default.

### `Random:VectorInSphere([radius: number])`

Gives: `Vector3`

A point somewhere inside a ball around 0 0 0; radius is 1 by default.
