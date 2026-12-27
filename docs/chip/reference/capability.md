# Capability

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

What a handle can do besides what it is: what IsA asks before a member only some types have.

| Member | Value | What it is |
|---|---|---|
| `Capability.Damageable` | 0 | Has health: Health and MaxHealth. |
| `Capability.Movable` | 1 | Has a velocity: Velocity, SetVelocity, AddVelocity. |
| `Capability.Physical` | 2 | Is a physics body: Mass, Frozen, SetFrozen, and all of Movable. |
| `Capability.Modeled` | 3 | Shows a model: Model, SetColor. |
| `Capability.Seat` | 4 | Can be sat in: IsOccupied, Occupant, Eject. |
