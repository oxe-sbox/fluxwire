# Sound

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Sounds the chip plays in the world, for every player near enough to hear them. A sound is named by the path of a sound event ("sounds/kenney/ui/ui.button.press.sound") or by a sound package on sbox.game ("org.name"), as a Sound Emitter's is; a name that holds no sound plays nothing. The server's switch for sounds silences chips and Sound Emitters alike.

### `Sound.Loop(sound: string, position: Vector3, [volume: number], [pitch: number])`

Gives: `Sound`

A sound that plays over and over at a place until the script stops it, as a handle; nil and why when it is refused. The handle sets how loud and how high it plays and ends it (SetVolume, SetPitch, Stop). It goes when the chip stops, and a player who joins later hears it too.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.NotFound`, `Failure.BadValue`, `Failure.TooMany`.*

### `Sound.LoopOn(sound: string, entity: Entity, [volume: number], [pitch: number])`

Gives: `Sound`

A sound that plays over and over on a thing the chip may see, and goes where it goes; it ends when the thing is gone. The rest is as Sound.Loop.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotFound`, `Failure.BadValue`, `Failure.TooMany`.*

### `Sound.Play(sound: string, position: Vector3, [volume: number], [pitch: number])`

Gives: `boolean`

Plays a sound once at a place. volume goes from 0 to 1 (1 when left out), pitch from 0.25 to 4 (1 as recorded). It plays to its end and cannot be stopped: Sound.Loop gives a sound a script holds on to. At most ten a second for all of a player's chips; Failure.TooMany for one that came too soon.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.NotFound`, `Failure.BadValue`, `Failure.TooMany`.*

### `Sound.PlayOn(sound: string, entity: Entity, [volume: number], [pitch: number])`

Gives: `boolean`

Plays a sound once on a thing the chip may see, and the sound goes where the thing goes. The rest is as Sound.Play.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.NotFound`, `Failure.BadValue`, `Failure.TooMany`.*

### `Sound.Path`

Gives: `string`

The sound it plays, as it was named to Sound.Loop.

*Runs on the server; costs 4 steps.*

### `Sound.Pitch`

Gives: `number`

How high it plays: 1 as recorded, 2 an octave up.

*Runs on the server; costs 4 steps.*

### `Sound:SetPitch(pitch: number)`

Gives: `boolean`

How high it plays, from 0.25 to 4: 1 as recorded, 2 an octave up and twice as fast.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Sound:SetVolume(volume: number)`

Gives: `boolean`

How loud it plays, from 0 (silent) to 1. Each player's own volume for FluxWire's sounds scales it.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`, `Failure.BadValue`.*

### `Sound:Stop()`

Gives: `boolean`

Ends the sound for everyone; its handle is gone with it.

*Runs on the server; needs `Library.Sound`; costs 10 steps; can refuse with `Failure.NotAllowed`, `Failure.Invalid`.*

### `Sound.Volume`

Gives: `number`

How loud it plays, from 0 to 1.

*Runs on the server; costs 4 steps.*
