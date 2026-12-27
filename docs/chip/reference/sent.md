# Sent

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

The game's own entities, made by the chip: a chair, an NPC, a vehicle, a light, a weapon. They are named by the path of their .sent file, belong to the chip's owner, count against Sandbox's limits as if the owner had spawned them by hand, and go when the chip stops. Admins only unless the server opens it.

### `Sent.Create(path: string, position: Vector3, [angles: Angles])`

Gives: `Entity`

One of the game's entities at the position, as a handle; nil and why when it is refused. The path is that of its .sent file: "entities/sents/chairs/office-chair.sent", "entities/sents/npc/combat_npc.sent", "vehicles/buggy/buggy.sent", "weapons/usp/usp.sent" for a weapon lying in the world. What the handle can do depends on what was made: an NPC's is an NPC, a vehicle's a Vehicle. Failure.TooMany also when Sandbox's own limit for the owner is reached, Failure.NotFound also for a FluxWire part, which only the tools place, and Failure.Invalid while the owner is not in the game.

*Runs on the server; needs `Library.Sent`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.TooMany`, `Failure.NotFound`, `Failure.BadValue`, `Failure.Invalid`.*
