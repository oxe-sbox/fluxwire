# Part

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

A FluxWire part: a gate, a screen, the chip itself. A script reaches its ports by name.

### `Part:Output(name: string)`

Gives: `any`

What an output of a FluxWire part of the owner's holds, such as a button's Count; nil and why without such an output.

*Runs on the server; costs 4 steps; can refuse with `Failure.Invalid`, `Failure.NoOutput`.*

### `Part:SetInput(name: string, value)`

Gives: `boolean`

Drives an input of a FluxWire part of the owner's without a wire to it, such as a lamp's On. Failure.NoInput when the part has none of that name or a wire feeds it: the wire wins.

*Runs on the server; costs 10 steps; can refuse with `Failure.Invalid`, `Failure.BadValue`, `Failure.NoInput`.*
