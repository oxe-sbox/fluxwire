# Entity

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Anything in the world a chip can hold: every handle is one. A thing of no other type, such as one of Sandbox's own entities, is only this, and is also what its parts make it: Physical with a body, Modeled with a model.

### `Entity.Angles`

Gives: `Angles`

How it is turned: pitch, yaw and roll in degrees. A player's are where they look.

*Runs on the server; costs 4 steps.*

### `Entity.BoxCenter`

Gives: `Vector3`

Where the middle of that box lies in the world. Its top is at BoxCenter.z + BoxSize.z / 2.

*Runs on the server; costs 10 steps.*

### `Entity.BoxSize`

Gives: `Vector3`

How large the box around it is, along the world's axes: a prop standing upright is BoxSize.z high.

*Runs on the server; costs 10 steps.*

### `Entity:Extinguish()`

Gives: `boolean`

Puts out the fire on an object of the owner's, whoever lit it. Failure.NotPossible for one that does not burn, and on a player.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Entity.Id`

Gives: `string`

The object's id, as text.

*Runs on the server; costs 4 steps.*

### `Entity:IsA(type: EntityType)`

Gives: `boolean`

Whether it is of a type or has a capability: p:IsA( EntityType.Player ), p:IsA( EntityType.Character ), p:IsA( Capability.Damageable ). type( p ) names its own type alone; every handle is an EntityType.Entity.

*Runs on the server.*

### `Entity.IsBurning`

Gives: `boolean`

Whether it is on fire.

*Runs on the server; costs 4 steps.*

### `Entity.IsOwn`

Gives: `boolean`

Whether it belongs to the chip's owner.

*Runs on the server; costs 4 steps.*

### `Entity.IsValid`

Gives: `boolean`

Whether the object still exists and the chip may see it.

*Runs on the server; costs 4 steps.*

### `Entity.Name`

Gives: `string`

The object's or player's name.

*Runs on the server; costs 4 steps.*

### `Entity.Owner`

Gives: `Player`

Who owns it, as a handle; nil for the map's objects and for a player.

*Runs on the server; costs 4 steps.*

### `Entity.Position`

Gives: `Vector3`

Where it is.

*Runs on the server; costs 4 steps.*

```lua
local Target = Chip.Input("Target", PortType.Entity)
local Distance = Chip.Output("Distance", PortType.Number)
local me = Entities.Self()
Chip.Every(0.25, function()
	local target = Target.Value
	if target then Distance.Value = target.Position:Distance(me.Position) end
end)
```

### `Entity:Remove()`

Gives: `boolean`

Removes an object of the owner's; Failure.NotPossible on a player.

*Runs on the server; needs `Library.Physics`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotPossible`.*

### `Entity:SetAngles(angles: Angles)`

Gives: `boolean`

Turns an object of the owner's to pitch, yaw and roll in degrees (the Physics library). On a player it turns where they look and needs PlayerControl; their roll stays.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Entity:SetPosition(position: Vector3)`

Gives: `boolean`

Moves an object of the owner's (the Physics library); on a player it needs PlayerControl.

*Runs on the server; needs `Library.Physics`, `Library.PlayerControl`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

```lua
local Target = Chip.Input("Target", PortType.Entity)
local Lift = Chip.Input("Lift", PortType.Trigger)
Lift.Changed:Connect(function()
	local target = Target.Value
	if not target then return end
	local ok, why = target:SetPosition(target.Position + Vector3.Up * 50)
	if not ok then print("not moved:", why) end
end)
```

### `Entity:ToLocal(point: Vector3)`

Gives: `Vector3`

A point of the world told in the thing's own space: x is how far in front of it the point lies, y how far to its left, z how far above. nil for a thing that is gone.

*Runs on the server; costs 4 steps.*

### `Entity:ToWorld(point: Vector3)`

Gives: `Vector3`

A point told in the thing's own space as a point of the world: e:ToWorld( Vector3( 50, 0, 0 ) ) is 50 units in front of it, however it is turned. nil for a thing that is gone.

*Runs on the server; costs 4 steps.*
