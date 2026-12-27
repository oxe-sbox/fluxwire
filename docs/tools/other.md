# Other

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Turret

<img src="../../images/tools/turret.jpg" alt="The Turret tool's page" width="300" align="right">

Fires along its barrel while Fire is true, at the rate, damage and spread set when it was placed; Shoot fires once per pulse, no faster than that rate. Damage counts as its owner's: the server's PvP rule applies. Fired pulses with every shot; HitEntity and HitPos are what and where its last shot hit.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Fire` | Bool | Fires at its set rate while true. |
| `Shoot` | Trigger | Fires one shot per pulse, no faster than its rate. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Fired` | Trigger | Pulses with every shot. |
| `HitEntity` | Entity | What its last shot hit; with several bullets, the one in the middle. |
| `HitPos` | Vector | Where its last shot ended, as a point in the world; with several bullets, the one in the middle. |

**Settings**

| Setting | What it does |
|---|---|
| Damage | Damage per shot; the server caps it. |
| Force | Push on what is hit, per shot; the server caps it like a forcer's strength. |
| Shots per second | How fast it fires while Fire is true; the server caps it. |
| Shot sound | What a shot sounds like; Silent fires without a sound. |
| Spread | How far a shot may stray from the barrel, in degrees. |
| Tracer | The line a shot draws from the muzzle. Without it the flash and the impact remain. |
| Bullets per shot | Several bullets share the shot's damage and force and fill the cone of its spread. The server's shots per second count every bullet. |
| Range | How far a bullet flies. |

**Models** (13): Cannon, Colt 1911, SMG, M4A1, M700, Magnum, Minigun, MP5, Recoilless rifle, Rifle, Shotgun, M4 shotgun, USP

<br clear="right">

## Igniter

<img src="../../images/tools/igniter.jpg" alt="The Igniter tool's page" width="300" align="right">

Sets fire to what is in front of it when Ignite turns true: a prop, an NPC or a vehicle, never a player. What burns already goes on burning. An Extinguish pulse puts out what is in front of it. With a burn time set in its tool it puts its own fire out after that long.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Ignite` | Bool | Turning true sets fire to what is in front of it. A toggle lights only when it turns on. |
| `Extinguish` | Trigger | A pulse puts out what burns in front of it, whoever lit it. |

**Settings**

| Setting | What it does |
|---|---|
| Burn time (seconds) | After this many seconds the igniter puts its fire out again; at 0 it burns until it goes out by itself. |
| Ignite when placed | Sets fire to what is in front of it the moment it is placed; a wire into Ignite takes over. |
| Range | How far it reaches; the server caps it like a ranger's beam. |
| Show beam | Draws the beam to what it hits, for everyone; it flashes when the igniter fires. |

**Models** (4): Burner, Fire extinguisher, Gas cylinder, Petrol can

<br clear="right">

## Sound Emitter

<img src="../../images/tools/sound.jpg" alt="The Sound Emitter tool's page" width="300" align="right">

Plays its sound once on every Play pulse, and over and over while On is true; Stop ends it. Pitch 1 is normal. A text wired to Sound names another of the game's sound events, such as sounds/error.sound, in place of the one picked in its tool. Duration is the sound's length in seconds, Playing is true while it is heard.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Play` | Trigger | Plays the sound once per pulse, at most ten times a second. |
| `Pitch` | Number | How high it sounds, 0.25 to 4; 1 is normal and the value when unconnected. |
| `Volume` | Number | How loud it plays, 0 to 1; each player's own volume setting applies on top. |
| `On` | Bool | Repeats the sound over and over while true. |
| `Stop` | Trigger | A pulse ends the sound; the loop stays off until On turns true again. |
| `Sound` | String | The path of a sound in the game's files, such as sounds/error.sound; wired and valid, it replaces the sound picked in the tool. Packages from sbox.game come only from the tool. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Duration` | Number | Length of the sound in seconds, once it has loaded. |
| `Playing` | Bool | True while the loop runs or the sound of a Play pulse is still playing. |

**Settings**

| Setting | What it does |
|---|---|
| Range | How far it is heard: the sound fades towards this distance. |

<br clear="right">

## User

<img src="../../images/tools/user.jpg" alt="The User tool's page" width="300" align="right">

Presses what is in front of it — a button, a door — while Fire is true, as a player holding Use. Seats only take players.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Fire` | Bool | Presses what is in front of it while true, and lets go when false. |

**Settings**

| Setting | What it does |
|---|---|
| Pressing from the start | Holds Use on what is in front of it from the moment it is placed; a wire into Fire takes over. |
| Range | How far it reaches; the server caps it like a ranger's beam. |
| Show beam | Draws the beam to what it hits, for everyone; bright while it presses. |

<br clear="right">
