# Physics

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Thruster

<img src="../../images/tools/thruster.jpg" alt="The Thruster tool's page" width="300" align="right">

Pushes what it is attached to into the surface it was placed on. Force is -1..1 of its strength.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Force` | Number | Share of its strength, -1 to 1; negative pushes back unless set to one way. |

**Settings**

| Setting | What it does |
|---|---|
| Force | How hard it pushes from the moment it is placed, -1 to 1; a wire into Force takes over. |
| One way | Only ever pushes: a negative Force does nothing. |
| Sound | The drone of Sandbox's thruster while it pushes. |
| Flame | The flame of Sandbox's thruster while it pushes. |
| Strength | Push at Force 1; the server caps it. |

**Models** (30): Beer cask, Beer keg, Tall beer keg, Bucket, Camera dome, Tin can, Cement mixer, Cola can, Small, Fire extinguisher, Gas cylinder, Wide gas cylinder, Tall gas cylinder, Industrial light, Kick stool, Large, Large nozzle, Medium, Medium nozzle, Oil drum, Park bin, Roof vent, Large roof vent, PVC roof vent, Round roof vent, Wide roof vent, Small nozzle, Studio light, Traffic cone, Water drum

<br clear="right">

## Vector Thruster

<img src="../../images/tools/vector_thruster.jpg" alt="The Vector Thruster tool's page" width="300" align="right">

Pushes what it is attached to along the Force vector, scaled by its strength and by Mul.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Force` | Vector | Direction and share of its strength, at most length 1; its own axes unless set to world. |
| `Mul` | Number | Scales Force before it is held to length 1; unconnected is 1. |

**Settings**

| Setting | What it does |
|---|---|
| Sound | The drone of Sandbox's thruster while it pushes. |
| Flame | The flame of Sandbox's thruster while it pushes. |
| Strength | Push for a Force vector of length 1; the server caps it. |
| World axes | Off: Force is relative to the thruster. On: Force is in world axes. |

<br clear="right">

## Freezer

<img src="../../images/tools/freezer.jpg" alt="The Freezer tool's page" width="300" align="right">

Freezes a prop while Freeze is true. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Set to the whole contraption, it freezes everything joined to that prop that is yours.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Freeze` | Bool | Freezes the prop while true; false lets it move again. |
| `Entity` | Entity | What it acts on: an entity from a Target Finder, an Entity Probe or an Entity gate. Only props of yours, never players. Wired but empty: it acts on nothing. |

**Settings**

| Setting | What it does |
|---|---|
| Frozen at start | The prop is frozen the moment the freezer is placed; a wire into Freeze takes over. |
| Whole contraption | Freezes everything joined to the prop that is yours, not only the prop itself. |
| Sound | Its click when it freezes and lets go. |

<br clear="right">

## Forcer

<img src="../../images/tools/forcer.jpg" alt="The Forcer tool's page" width="300" align="right">

Pushes whatever is in front of it. Force is -1..1 of its strength; negative pulls. Length above 0 reaches that far instead of the range it was placed with. Its tool sets whether it pushes at the point its beam ends on or through the middle, and whether it recoils.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Force` | Number | Push as a share of its strength, -1 to 1; negative pulls. |
| `Length` | Number | Above 0, how far it reaches instead of its placed range; the server caps it. |

**Settings**

| Setting | What it does |
|---|---|
| Range | How far the beam reaches; the server caps it. |
| Show beam | Draws the beam from the forcer to what it hits, for everyone: dim while it waits, bright while it pushes. |
| Strength | Push at Force 1; the server caps it. |
| Push at the centre | The push goes through the middle of what it hits, which moves without turning. Off: at the point the beam ends on. |
| Recoil | What the forcer sits on is pushed the other way as hard. |

<br clear="right">

## Explosive

<img src="../../images/tools/explosive.jpg" alt="The Explosive tool's page" width="300" align="right">

Explodes when Detonate turns true, and is gone. Damage counts as its owner's: the server's PvP rule applies. Set to chain reaction in its tool, an explosion that reaches it sets it off too.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Detonate` | Bool | Turning true sets it off, after the fuse set in its tool. |

**Settings**

| Setting | What it does |
|---|---|
| Damage | How much damage the blast does; the server caps it. |
| Fuse (seconds) | Seconds from Detonate to the blast; once lit, it goes off whatever the wire does next. |
| Radius | How far the blast reaches; the server caps it. |
| Survives its blast | Stays and goes off again at the next rise of Detonate. The server sets the pause in between and can switch this off. |
| Push | How hard the blast throws what has physics; 1 is Sandbox's dynamite, 0 only hurts. |
| Chain reaction | Any explosion whose radius reaches it sets it off, so a row of them goes off one after the other. |

**Models** (2): Dynamite, Oil drum

<br clear="right">

## Weight

<img src="../../images/tools/weight.jpg" alt="The Weight tool's page" width="300" align="right">

Sets the mass of a prop of yours, in kg, while Weight is above 0; 0 gives the prop its own mass back. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Mass is what the prop weighs now.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Weight` | Number | Mass in kg, up to 50,000; 0 or below gives the prop its own mass back. |
| `Entity` | Entity | What it acts on: an entity from a Target Finder, an Entity Probe or an Entity gate. Only props of yours, never players. Wired but empty: it acts on nothing. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Mass` | Number | What the prop weighs now, in kg; 0 with no prop. |

**Settings**

| Setting | What it does |
|---|---|
| Weight | The prop's mass in kg from the moment the weight is placed; 0 leaves its own. A wire into Weight takes over. |

<br clear="right">

## Gimbal

<img src="../../images/tools/gimbal.jpg" alt="The Gimbal tool's page" width="300" align="right">

While On, turns itself so its top points at Target — and with it the parts placed on it, such as a turret. With a turn speed set in its tool it turns that fast and no faster; OnTarget is true once it points there.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | Turns toward Target while true; false keeps the last direction. |
| `Target` | Vector | World position its top points at. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `OnTarget` | Bool | True while its top points at Target, within a degree. |

**Settings**

| Setting | What it does |
|---|---|
| Turn speed | Degrees a second it turns at most; 0 points at its target at once. |

<br clear="right">

## Grabber

<img src="../../images/tools/grabber.jpg" alt="The Grabber tool's page" width="300" align="right">

Welds the prop in front of it to itself while Grab is true and lets go when it turns false: the hand of a crane or a claw. Only props you may edit, never a player. Its tool can take gravity off what it holds.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Grab` | Bool | Turning true grabs what is in front of it; turning false lets go. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Holding` | Bool | True while it holds something. |
| `Entity` | Entity | What it holds; none while it holds nothing. |

**Settings**

| Setting | What it does |
|---|---|
| Range | How far it reaches for something to hold; the server caps it like a ranger's beam. |
| Show beam | Draws the beam as far as it reaches, for everyone: dim while it waits, bright while it holds. |
| No gravity while held | What it holds does not fall until it lets go: gravity does not pull on the load. |
| Sound | Its click when it grabs and lets go. |

<br clear="right">

## Teleporter

<img src="../../images/tools/teleporter.jpg" alt="The Teleporter tool's page" width="300" align="right">

Moves the prop it sits on, with everything joined to it, to Position when Teleport pulses, and with Angles wired turns it to those angles. Only props of yours. Ready is false while it rests after a jump; Teleported pulses when it has moved, Failed when a jump was refused. Acts on the entity wired to Entity instead of the prop it sits on.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Position` | Vector | Where to, as a point in the world. |
| `Teleport` | Trigger | Moves on each pulse, unless it rests. |
| `Entity` | Entity | The prop to move, instead of the one it sits on. |
| `Angles` | Vector | Wired, the prop is turned to these angles (pitch, yaw, roll, as an Entity Probe gives them), and the build with it. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Ready` | Bool | True when it can move; false while it rests after a jump. |
| `Teleported` | Trigger | Pulses when it has moved. |
| `Failed` | Trigger | Pulses when a jump was asked for and refused: the server has teleporters off, the place is out of reach, or a piece of the build is fixed to the map or not yours. |

**Settings**

| Setting | What it does |
|---|---|
| Effect | A jump shows a burst at both ends. |
| Sound | A jump is heard where it leaves and where it arrives, and a refused one at the teleporter. |

<br clear="right">

## Prop Spawner

<img src="../../images/tools/prop_spawner.jpg" alt="The Prop Spawner tool's page" width="300" align="right">

Spawns a copy of the prop it sits on when Spawn pulses, like Wiremod's Prop Spawner: above itself, or at Position when that is wired. Only props of yours are copied. The copies are your props; they go with the part, on Clear, and after the seconds set in the tool.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Spawn` | Trigger | Spawns one copy on a pulse, at most one a tick. |
| `Clear` | Trigger | A pulse removes all of this spawner's copies. |
| `Position` | Vector | Where the copy appears, as a point in the world. Unwired, it appears above the part. |
| `Entity` | Entity | The prop that is copied, in place of the one it sits on. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Count` | Number | How many of this spawner's copies stand now. |
| `Last` | Entity | The copy spawned last that still stands, as an entity. |
| `Props` | Array | All copies that still stand, as a list of entities, the oldest first. |

**Settings**

| Setting | What it does |
|---|---|
| Copies start frozen | A copy stays where it appears instead of falling. |
| Seconds a copy stays | 0: it stays until Clear pulses or the spawner goes. |
| Sound | Its sound when a copy appears. |

<br clear="right">

## Wheel

<img src="../../images/tools/wheel.jpg" alt="The Wheel tool's page" width="300" align="right">

A wheel on an axle, joined to the prop it was placed on. Throttle is -1..1 of its speed, Brake holds it, Steer is -1..1 of its steer angle. RPM is how fast it turns.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Throttle` | Number | -1..1 of its speed; at 0 the wheel rolls free. |
| `Brake` | Bool | While true the axle holds the wheel; Throttle does not count then. |
| `Steer` | Number | -1..1 of the steer angle. A wheel nothing ever steered keeps its stiff axle. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `RPM` | Number | Turns a minute, positive the way Throttle drives it. |

**Settings**

| Setting | What it does |
|---|---|
| Power | How hard it pulls and brakes. |
| Reversed | Flips which way Throttle turns it: the wheels on a car's other side. |
| Speed | How fast Throttle 1 turns it. |
| Steer angle | How far Steer 1 turns it, in degrees. |
| Grip | The tyre's friction; 0 leaves it what its surface gives it. |

<br clear="right">

## Hoverball

<img src="../../images/tools/hoverball.jpg" alt="The Hoverball tool's page" width="300" align="right">

Holds what it is attached to at a height while On, like Wiremod's hoverball: gravity does not pull on it then. It holds the height it has when it is switched on, Climb moves that height up and down, and a new Target is the height itself, in world units. Height is where it is, Target the height it holds.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | Holds its height while true; false lets it fall again. Unwired it is on. |
| `Target` | Number | A new value is the height it holds, as world z in units; without one, the height it has when it is switched on. |
| `Climb` | Number | Moves the height it holds, -1 to 1 of its climb speed. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Height` | Number | How high it is now, as world z in units. |
| `Target` | Number | The height it holds; switched off, its own. |

**Settings**

| Setting | What it does |
|---|---|
| On at start | It holds its height from the moment it is placed; a wire into On takes over. |
| Climb speed | How fast Climb moves the height at 1, in units a second. |
| Air resistance | Above 0 it also slows sideways and reaches its height more stiffly. |

<br clear="right">

## Clutch

<img src="../../images/tools/clutch.jpg" alt="The Clutch tool's page" width="300" align="right">

Friction against turning between the prop it sits on and the prop it is linked to with its tool's right click, like Wiremod's clutch. A Grip of 0 lets the two turn freely against each other, 1 holds them with all its strength; nothing holds where they are. Placed on the world it brakes the linked prop. Slip is how fast the two turn against each other.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Grip` | Number | How hard it holds, 0 to 1 of its strength. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Slip` | Number | How fast the two props turn against each other, in degrees a second; 0 without a linked prop. |

**Settings**

| Setting | What it does |
|---|---|
| Strength | How hard it holds at a Grip of 1; counts in the lighter prop's mass, so small props and large ones are held alike. |
| Grip at start | The grip while no wire feeds Grip. |

<br clear="right">
