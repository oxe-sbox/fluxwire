# PortType

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

What a port carries: the type Chip.Input and Chip.Output take.

| Member | Value | What it is |
|---|---|---|
| `PortType.Number` | 0 | A number. |
| `PortType.Boolean` | 1 | true or false. |
| `PortType.Vector3` | 2 | A Vector3. |
| `PortType.String` | 3 | Text. |
| `PortType.Trigger` | 4 | A pulse: an input's Changed fires, an output fires with :Pulse(). |
| `PortType.Entity` | 5 | A player, an NPC or an object as a handle; nil for none. |
| `PortType.Array` | 6 | A table of values, 1 to n: numbers, booleans, strings, Vector3 and entities. An input gets a new table when its wire changes; an output sends a table when it is assigned. |
| `PortType.Link` | 7 | A FluxWire part itself, for an input: its Value is the Part, to read and drive by port name, or nil while nothing is wired. Takes only a part's Link output, so no prop or player ends up in it. Every FluxWire part has that output, a gate as well. |
| `PortType.Screen` | 8 | A Chip Screen itself, for an input: its Value is the Screen to show pictures on, or nil while nothing is wired. Takes only a Chip Screen's Link output. |
