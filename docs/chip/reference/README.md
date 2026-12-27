# Chip reference

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

Everything a chip script can use: 467 names. The same list is in the game, behind the book button of the chip editor, with a search. New here? Start with [the chip guide](../README.md).

## Globals

| Name | What it is | Members |
|---|---|---|
| [Globals](globals.md) |  | 22 |

## Libraries

| Name | What it is | Members |
|---|---|---|
| [Chat](chat.md) | The server's chat: every chip hears it, and a chip speaks to its owner alone. | 2 |
| [Chip](chip.md) | The chip itself: Inputs and Outputs declare its ports, Every runs a function on a beat, Tick, Used and Removed are its own events. | 10 |
| [Entities](entities.md) | The chip's place in the world, and what is around it. What a chip sees is the server's choice: by default its owner's objects and the players. | 8 |
| [math](math.md) | Numbers: Lua's functions, in radians, plus clamp, lerp and round. | 23 |
| [Particles](particles.md) | Particle emitters made by the chip: smoke, sparks, glowing dots. Every player sees them, and they go when the chip stops. Admins only unless the server opens it. | 1 |
| [Players](players.md) | Who is on the server, as handles, and what happens to them. | 11 |
| [Render](render.md) | Draws a picture for a Chip Screen: draw, then Render.Frame() gives the picture and screen:Show( picture ) puts it on a screen. 512 × 384 units; +x right, +y down; a colour is a Color. | 25 |
| [Sent](sent.md) | The game's own entities, made by the chip: a chair, an NPC, a vehicle, a light, a weapon. They are named by the path of their .sent file, belong to the chip's owner, count against Sandbox's limits as if the owner had spawned them by hand, and go when the chip stops. Admins only unless the server opens it. | 1 |
| [Server](server.md) | What the server is: read when needed, nothing here changes anything. | 4 |
| [table](table.md) | Tables as lists: insert, remove, sort, concat, unpack, and count and copy. | 7 |
| [task](task.md) | Waiting, and runs of their own. A loop with task.wait at the end of the script repeats for as long as the chip lives; while it waits, a chip costs nothing. | 4 |

## Types of values

| Name | What it is | Members |
|---|---|---|
| [Angles](angles.md) |  | 11 |
| [Character](character.md) | What a player and an NPC share: eyes, health, a body that walks. Nothing is only a Character. | 6 |
| [Color](color.md) |  | 22 |
| [Connection](connection.md) |  | 2 |
| [Damage](damage.md) |  | 7 |
| [Damageable](damageable.md) | A capability: it has health. | 3 |
| [Emitter](emitter.md) | A source of particles, made by Particles.Create: smoke, sparks, glowing dots. It has no model and no body. | 19 |
| [Entity](entity.md) | Anything in the world a chip can hold: every handle is one. A thing of no other type, such as one of Sandbox's own entities, is only this, and is also what its parts make it: Physical with a body, Modeled with a model. | 17 |
| [Enum](enum.md) |  | 2 |
| [Event](event.md) |  | 2 |
| [Explosion](explosion.md) |  | 5 |
| [Grid](grid.md) | A grid of characters to draw a board, a table or a console into. Its Text goes over one string output into a Text Screen: one wire for the whole picture. | 10 |
| [Hologram](hologram.md) | Models without physics, made by the chip; they go when it stops. Admins only unless the server opens it. | 5 |
| [Input](input.md) | The keys of the chip's owner, by the game's actions: InputAction.Forward, InputAction.Jump, InputAction.Attack1 and the others of that enum. | 8 |
| [Live](live.md) |  | 5 |
| [Mesh](mesh.md) | Shapes built from points, for holograms: Mesh.Create( points ) gives a Mesh, Hologram.FromMesh shows it. | 2 |
| [Modeled](modeled.md) | A capability: it shows a model, which can be tinted. | 3 |
| [Movable](movable.md) | A capability: it has a speed, and a push changes it. | 3 |
| [NPC](npc.md) | One of the game's NPCs. | 1 |
| [Output](output.md) |  | 3 |
| [Part](part.md) | A FluxWire part: a gate, a screen, the chip itself. A script reaches its ports by name. | 2 |
| [Physical](physical.md) | A capability: it has a body with a mass that can be frozen. What has a body can be pushed too. | 14 |
| [Picture](picture.md) |  | 2 |
| [Player](player.md) | A player on the server. | 12 |
| [Prop](prop.md) | Props made by the chip. They belong to its owner and go when the chip stops. Admins only unless the server opens it. | 2 |
| [Random](random.md) |  | 8 |
| [Screen](screen.md) | A Chip Screen: the part a chip shows its pictures on and that tells it where a player touches. | 9 |
| [Seat](seat.md) | A capability: someone can sit in it. A vehicle is one, and so is a chair. | 3 |
| [Sound](sound.md) | Sounds the chip plays in the world, for every player near enough to hear them. A sound is named by the path of a sound event ("sounds/kenney/ui/ui.button.press.sound") or by a sound package on sbox.game ("org.name"), as a Sound Emitter's is; a name that holds no sound plays nothing. The server's switch for sounds silences chips and Sound Emitters alike. | 10 |
| [string](string.md) | Text. Every function here is also a method of a string: text:upper(). | 29 |
| [Task](task.md) |  | 1 |
| [Trace](trace.md) |  | 4 |
| [Vector3](vector3.md) |  | 24 |
| [Vehicle](vehicle.md) | A vehicle with wheels. | 8 |

## Enums

| Name | What it is | Members |
|---|---|---|
| [Capability](capability.md) | What a handle can do besides what it is: what IsA asks before a member only some types have. | 5 |
| [DamageTag](damagetag.md) | What kind a hit is, for damage:HasTag: the tags Sandbox puts on its damage. | 10 |
| [EntityType](entitytype.md) | What a handle is, as type() names it: what Entities.Find looks for and IsA asks. | 11 |
| [Failure](failure.md) | Why a call was refused: what an action gives after false and a question after nil, as in local ok, why = prop:SetPosition( there ). | 9 |
| [Font](font.md) | The font of a text on a Chip Screen, for Render.SetFont. | 3 |
| [Headlights](headlights.md) | How a vehicle's headlights are switched: what vehicle.Lights says and vehicle:SetLights takes. | 3 |
| [InputAction](inputaction.md) | One of the actions the chip's owner has keys for: what Input.IsDown asks and the Input events hand over. | 12 |
| [Library](library.md) | A library a server allows a chip or not: what Chip.Allows asks. | 12 |
| [ParticleTexture](particletexture.md) | What one particle of an emitter looks like: what emitter:SetTexture takes. | 4 |
| [PortType](porttype.md) | What a port carries: the type Chip.Input and Chip.Output take. | 9 |
| [TaskStatus](taskstatus.md) | Where a task stands: what its Status gives. | 4 |
| [TextAlign](textalign.md) | Where a text lies to the x it is drawn at, for Render.SetTextAlign. | 3 |

## Events

What a script can connect a handler to.

| Event | The handler gets | When |
|---|---|---|
| [`Chat.Said`](chat.md#chatsaid) | player, text | An event when a player wrote in the chat. |
| [`Chip.Removed`](chip.md#chipremoved) |  | An event when the chip is being removed: a short last run, up to its first wait. |
| [`Chip.Tick`](chip.md#chiptick) | seconds | An event every tick. A chip that listens never rests, and every tick costs steps before the handler's first line: a task that waits is cheaper. |
| [`Chip.Used`](chip.md#chipused) | player | An event when someone pressed the use key on the chip. Only a chip that listens takes the key. |
| [`Entities.Created`](entities.md#entitiescreated) | entity | An event when a player spawned something the chip may see. |
| [`Entities.Died`](entities.md#entitiesdied) | entity, attacker | An event when an NPC or another thing with health died. |
| [`Entities.Exploded`](entities.md#entitiesexploded) | explosion | An event when something blew up: dynamite, a grenade, a rocket. |
| [`Entities.Hurt`](entities.md#entitieshurt) | entity, damage | An event when an NPC or another thing with health took damage. A player's damage is Players.Hurt. |
| [`Input.Changed`](input.md#inputchanged) | value | An event whenever the input changes or is pulsed. |
| [`Input.KeyPressed`](input.md#inputkeypressed) | action | An event when the chip's owner pressed one of the actions' keys. |
| [`Input.KeyReleased`](input.md#inputkeyreleased) | action | An event when the chip's owner let one of the actions' keys go. |
| [`Input.Pressed`](input.md#inputpressed) |  | A boolean input's event: when it becomes true. |
| [`Input.Released`](input.md#inputreleased) |  | A boolean input's event: when it becomes false. |
| [`Players.Died`](players.md#playersdied) | player, attacker | An event when a player died. |
| [`Players.EnteredSeat`](players.md#playersenteredseat) | player, seat | An event when a player sat down in a seat or took the wheel of something. |
| [`Players.Hurt`](players.md#playershurt) | player, damage | An event when a player took damage. |
| [`Players.Joined`](players.md#playersjoined) | name, steamId | An event when someone joined the server. Their handle comes with Spawned. |
| [`Players.Killed`](players.md#playerskilled) | player, victim | An event when a player killed another player or an NPC. |
| [`Players.LeftSeat`](players.md#playersleftseat) | player, seat | An event when a player got up from a seat or let go of what they drove. |
| [`Players.Left`](players.md#playersleft) | name, steamId | An event when someone left. |
| [`Players.Spawned`](players.md#playersspawned) | player | An event when a player spawned or respawned. |
| [`Screen.Released`](screen.md#screenreleased) | player | An event when the player who touched this screen lets go. |
| [`Screen.Touched`](screen.md#screentouched) | x, y, player | An event when a player touches this screen: looks at it and presses the use key. |

## Types and capabilities of a handle

What `type( thing )` names and `thing:IsA( ... )` asks.

| Name | What it is |
|---|---|
| [`Entity`](entity.md) | Anything in the world a chip can hold: every handle is one. A thing of no other type, such as one of Sandbox's own entities, is only this, and is also what its parts make it: Physical with a body, Modeled with a model. |
| [`Character`](character.md) | What a player and an NPC share: eyes, health, a body that walks. Nothing is only a Character. |
| [`Player`](player.md) | A player on the server. |
| [`NPC`](npc.md) | One of the game's NPCs. |
| [`Prop`](prop.md) | A prop: a model with a body, as the spawn menu and Prop.Create make them. |
| [`Vehicle`](vehicle.md) | A vehicle with wheels. |
| [`Hologram`](hologram.md) | A model without a body, made by Hologram.Create: nothing touches it and nothing pushes it. |
| [`Emitter`](emitter.md) | A source of particles, made by Particles.Create: smoke, sparks, glowing dots. It has no model and no body. |
| [`Sound`](sound.md) | A sound that keeps playing, made by Sound.Loop or Sound.LoopOn. It has a place and nothing else: no model and no body. |
| [`Part`](part.md) | A FluxWire part: a gate, a screen, the chip itself. A script reaches its ports by name. |
| [`Screen`](screen.md) | A Chip Screen: the part a chip shows its pictures on and that tells it where a player touches. |
| [`Damageable`](damageable.md) | A capability: it has health. |
| [`Movable`](movable.md) | A capability: it has a speed, and a push changes it. |
| [`Physical`](physical.md) | A capability: it has a body with a mass that can be frozen. What has a body can be pushed too. |
| [`Modeled`](modeled.md) | A capability: it shows a model, which can be tinted. |
| [`Seat`](seat.md) | A capability: someone can sit in it. A vehicle is one, and so is a chair. |

## Directives

Lines at the top of a script.

| Line | What it does |
|---|---|
| `--@name text` | What the chip is called in the world and in the console. Like every --@ line it stands at the top of the script, before the first line of code. |
| `--@author text` | Who wrote the script, shown with the chip's name. |
| `--@version number` | The version of the chip language the script is written for. Leave it out: a script without it is version 1 for good, and a newer FluxWire still reads it the old way. |
| `--@server` | The script runs on the server. That is where every chip runs, so the line changes nothing. |
