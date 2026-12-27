# Detection

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Ranger

<img src="../../images/tools/ranger.jpg" alt="The Ranger tool's page" width="300" align="right">

Measures the distance to whatever is in front of it. Normal is the surface's direction where it hit, Entity what it hit. Length above 0 reaches that far instead of the range it was placed with. Its tool can make it read 0 without a hit, pass through the map, or end on water.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Length` | Number | Above 0, how far it reaches instead of its placed range; the server caps it. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Distance` | Number | How far away the hit is; the full range when nothing is hit. |
| `Hit` | Bool | True while the beam hits something. |
| `Position` | Vector | World position of the hit, or of the beam's end when nothing is hit. |
| `Normal` | Vector | Direction the hit surface faces; zero when nothing is hit. |
| `Entity` | Entity | What was hit, as an entity; none when nothing or the map is hit. |

**Settings**

| Setting | What it does |
|---|---|
| Range | How far the beam reaches; without a hit, Distance reads this. The server caps it. |
| Show beam | Draws the beam from the ranger to what it hits, for everyone. |
| Zero when nothing is hit | Distance reads 0, not the range, when the beam hits nothing. |
| Ignore the map | The beam passes through the map and ends only on things. |
| Hit water | The beam ends on water; Entity is then empty. |

<br clear="right">

## GPS

<img src="../../images/tools/gps.jpg" alt="The GPS tool's page" width="300" align="right">

Its own position in the world.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Position` | Vector | Its own position in world coordinates. |

<br clear="right">

## Speedometer

<img src="../../images/tools/speedometer.jpg" alt="The Speedometer tool's page" width="300" align="right">

How fast it is moving, and how fast it turns (degrees a second around each axis). Its tool sets the unit and whether Velocity counts along its own axes.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Speed` | Number | How fast it moves, in units a second. |
| `Velocity` | Vector | Its velocity along the world axes, in units a second. |
| `AngularVelocity` | Vector | How fast it turns around each axis, in degrees a second. |

**Settings**

| Setting | What it does |
|---|---|
| Unit | What Speed and Velocity count in: the game's units a second, km/h or mph. |
| Own axes | Velocity along the part's own axes and not the world's: a car reads its forward speed whichever way it points. |

<br clear="right">

## Gyroscope

<img src="../../images/tools/gyroscope.jpg" alt="The Gyroscope tool's page" width="300" align="right">

Its own rotation in degrees. Angles is all three as one vector.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Pitch` | Number | Tilt up or down, in degrees; never negative with 0 to 360 set in its tool. |
| `Yaw` | Number | Heading in degrees, -180 to 180, or 0 to 360 if set in its tool. |
| `Roll` | Number | Tilt to the side in degrees, -180 to 180, or 0 to 360 if set in its tool. |
| `Angles` | Vector | Pitch, yaw and roll as one vector, in that order. |

**Settings**

| Setting | What it does |
|---|---|
| 0 to 360 | Angles from 0 to 360 instead of -180 to 180. |

<br clear="right">

## Target Finder

<img src="../../images/tools/target_finder.jpg" alt="The Target Finder tool's page" width="300" align="right">

Finds the nearest player, NPC or prop in range, as its Targets setting says. Entity is the target itself, for an Entity Probe or the Entity gates. Count is how many are in range, Entities all of them as an array, the nearest first. While Hold is true it keeps its target as long as that stays in range.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Hold` | Bool | While true, it keeps its target as long as that stays in range. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Found` | Bool | True while it has a target. |
| `Position` | Vector | World position of the target; zero without one. |
| `Distance` | Number | How far away the target is; 0 without one. |
| `Count` | Number | How many matching targets are in range. |
| `Entity` | Entity | The target itself as an entity; none without a target. |
| `Entities` | Array | Every matching target in range as an array, the nearest first. |

**Settings**

| Setting | What it does |
|---|---|
| Ignore me | You are never the target of your own finder. |
| Closest | Nothing closer than this is a target. |
| Name contains | Only targets whose name contains this, ignoring case; empty for all. |
| Ignore my things | Nothing you placed is a target: a turret does not aim at its own base. |
| Model contains | Only targets whose model path contains this, ignoring case; empty for all. |
| Range | How far it looks; the server caps it. |
| Looks for | Whether it finds players, NPCs, props or everything that can move. |

<br clear="right">

## Entity Probe

<img src="../../images/tools/entity_probe.jpg" alt="The Entity Probe tool's page" width="300" align="right">

Tells everything about one thing: the entity wired to Entity (from a Target Finder, a Ranger, a Pod Controller), or with nothing wired the object it sits on. Kind is Player, NPC, Prop, Vehicle or Other; SteamId only a player has; Owner is the player a prop belongs to. With its tool's right click it reads another prop of yours instead.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Entity` | Entity | What it reads; with nothing wired the object it sits on. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Health` | Number | Health of the player, NPC or object; 0 without. |
| `Mass` | Number | The object's mass in kg; 0 for players and NPCs. |
| `Speed` | Number | How fast it moves, in units per second. |
| `Position` | Vector | World position of the thing. |
| `Owner` | Entity | The player who owns it, as an entity; none if nobody does. |
| `Name` | String | Name of the player, NPC or object. |
| `Frozen` | Bool | True while it is frozen. |
| `Entity` | Entity | The thing it reads itself, to pass on. |
| `Valid` | Bool | True while there is something to read. |
| `Kind` | String | What it is: Player, NPC, Prop, Vehicle or Other; empty without a thing. |
| `SteamId` | String | A player's Steam id, as text; empty for everything else. |
| `Velocity` | Vector | Where and how fast it moves, as a vector. |
| `Angles` | Vector | How it is turned: pitch, yaw and roll in degrees. |
| `MaxHealth` | Number | A player's or an NPC's highest health; 0 for objects. |
| `Armor` | Number | A player's armor; 0 for everything else. |
| `Model` | String | The model's path; empty for players. |
| `EyePosition` | Vector | A player's or an NPC's eyes; zero for objects. |
| `AimDirection` | Vector | Where a player or an NPC looks, as a direction; zero for objects. |

<br clear="right">

## Damage Sensor

<img src="../../images/tools/damage_sensor.jpg" alt="The Damage Sensor tool's page" width="300" align="right">

Hit pulses when the prop it sits on or a prop linked to it takes damage — right click the sensor with its tool, then props of yours, to link them. Damage is the last hit, Total the sum, Position where it struck, Attacker who dealt it. Reset sets Total back to 0.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Reset` | Trigger | A pulse sets Total back to 0. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Hit` | Trigger | Pulses on every hit to the prop it sits on or to a linked one. |
| `Damage` | Number | How much damage the last hit did. |
| `Total` | Number | All damage added up since placing or the last Reset. |
| `Attacker` | Entity | Who dealt the last hit, as an entity; none if nobody did. |
| `Position` | Vector | Where the last hit struck, in world coordinates. |

<br clear="right">

## Trigger

<img src="../../images/tools/trigger.jpg" alt="The Trigger tool's page" width="300" align="right">

Watches a box standing on it. Occupied while a player, NPC or prop is inside, as its Looks for setting says; Count is how many. Entity is who came in last, Entities all of them in the order they came. Entered and Left pulse when someone comes or goes. Its tool can move the box away from the part.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Occupied` | Bool | True while anybody is in the zone. |
| `Count` | Number | How many are in the zone. |
| `Entity` | Entity | Who came in last and is still inside; none while the zone is empty. |
| `Entities` | Array | Everybody in the zone as an array, in the order they came. |
| `Entered` | Trigger | Pulses when someone comes into the zone. |
| `Left` | Trigger | Pulses when someone leaves the zone. |

**Settings**

| Setting | What it does |
|---|---|
| Height | How far the zone rises from the surface the part sits on. |
| Ignore me | You never set off your own trigger. |
| Only my things | Only what you placed sets it off, and of the players only you. |
| Shift along | Moves the zone away from the part, along it. |
| Shift across | Moves the zone away from the part, across it. |
| Shift up | Lifts the zone off the surface; negative sinks it in. |
| Length | The zone's side along the part; the server caps each side. |
| Looks for | Whether players, NPCs, props or everything that can move sets it off. |
| Width | The zone's side across the part. |

<br clear="right">

## Water Sensor

<img src="../../images/tools/water_sensor.jpg" alt="The Water Sensor tool's page" width="300" align="right">

Whether it is under water, and how far below the surface.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `InWater` | Bool | True while it is under water. |
| `Depth` | Number | How far below the water's surface it is, in units; 0 out of the water. |

<br clear="right">
