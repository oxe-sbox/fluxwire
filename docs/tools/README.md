# Tools

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

Every tool of the FluxWire tab, in the tab's order. A tool places one part; its page in the spawn menu shows the part's ports, its models and its settings. Each part also has an output `Link`, which hands the part itself to a chip.

![Parts in several of their models](../../images/models.jpg)

## [Wiring](wiring.md)

| Tool | What its part does |
|---|---|
| [Wire](wiring.md#wire) | Click one end of the wire, then the other. Scroll picks the port. Hold Shift to pick several inputs, Alt for all inputs of a part. A click on a prop of yours wires it as an Entity. |
| [Debugger](wiring.md#debugger) | Click parts to keep their values on screen |
| [Schematic](wiring.md#schematic) | Click a part to see its whole circuit as a diagram |

## [Chips & Gates](chips-gates.md)

| Tool | What its part does |
|---|---|
| [Chip](chips-gates.md#chip) | Runs a Lua script. The script declares the chip's inputs and outputs. |
| [Gate](chips-gates.md#gate) | Places one gate of its list. Every gate with its ports: [Gates](../gates.md). |

## [Input & Output](input-output.md)

| Tool | What its part does |
|---|---|
| [Button](input-output.md#button) | On while held (or toggled on); Pressed pulses on every press. Count is the number of presses, User who pressed last. Value is its on or off value, set in its tool. |
| [Key Input](input-output.md#key-input) | Follows a keyboard key of the player who placed it. Value is 1 while the key is held and -1 while its second key is; in ramp mode holding a key moves Value between its limits, and Reset puts it back to its start. |
| [Keyboard](input-output.md#keyboard) | Use it and your keys go to the wires instead of the game, until you press Esc. Key is the key pressed last, Held the keys held now, Text the line typed so far. |
| [Text Input](input-output.md#text-input) | Use it to type a text. Submitted pulses when a text is entered, User is who entered it. |
| [Dial](input-output.md#dial) | A number you step up by using it, and down by using it while holding run. Reset sets it back to where it started, a wired Set moves it to that number whenever it changes. User is who turned it last. |
| [Radio](input-output.md#radio) | Sends SendA-SendD to every radio on the same channel, without wires. A-D carry what the others send. A wired Channel replaces the one it was placed with. |
| [Constant](input-output.md#constant) | Outputs fixed values. One part can hold several values of different types. |
| [Pod Controller](input-output.md#pod-controller) | The keys of whoever sits in a seat of the same contraption (welded or linked to it), like Wiremod's Pod Controller. Driver is who sits, AimPos where they look. Eject throws them out of the seat. Link is the controller itself: one wire into a chip's Link input, which then reads every key through Output. Linked to a seat with its tool's right click, only that seat counts. |
| [Text Receiver](input-output.md#text-receiver) | Hears the chat: Message is the last message a player wrote, Player who wrote it, and Received pulses for each one. |
| [Keypad](input-output.md#keypad) | Look at a key and use it to type a code: * takes it back, # enters it. Valid goes on for a while when the code is right, Invalid when it is not; User is who typed it. |
| [Eye Pod](input-output.md#eye-pod) | The mouse movement of whoever sits in a seat of the same contraption (welded or linked to it), like Wiremod's Eye Pod: aim a turret from the driver's seat. X and Y are the movement since the last reading, SumX and SumY add it up from the moment the driver sat down. Linked to a seat with its tool's right click, only that seat counts. |
| [Plug](input-output.md#plug) | The loose end of a connection without a wire between two contraptions, like Wiremod's plug. While a Socket holds it, SendA-SendD come out of the socket's A-D and the socket's SendA-SendD out of its own A-D. |
| [Socket](input-output.md#socket) | Holds a Plug of yours that comes close enough and carries four numbers each way while it does, like Wiremod's socket: SendA-SendD come out of the plug's A-D, the plug's SendA-SendD out of its own A-D. A Release pulse or a use on the socket lets the plug go. |

## [Detection](detection.md)

| Tool | What its part does |
|---|---|
| [Ranger](detection.md#ranger) | Measures the distance to whatever is in front of it. Normal is the surface's direction where it hit, Entity what it hit. Length above 0 reaches that far instead of the range it was placed with. Its tool can make it read 0 without a hit, pass through the map, or end on water. |
| [GPS](detection.md#gps) | Its own position in the world. |
| [Speedometer](detection.md#speedometer) | How fast it is moving, and how fast it turns (degrees a second around each axis). Its tool sets the unit and whether Velocity counts along its own axes. |
| [Gyroscope](detection.md#gyroscope) | Its own rotation in degrees. Angles is all three as one vector. |
| [Target Finder](detection.md#target-finder) | Finds the nearest player, NPC or prop in range, as its Targets setting says. Entity is the target itself, for an Entity Probe or the Entity gates. Count is how many are in range, Entities all of them as an array, the nearest first. While Hold is true it keeps its target as long as that stays in range. |
| [Entity Probe](detection.md#entity-probe) | Tells everything about one thing: the entity wired to Entity (from a Target Finder, a Ranger, a Pod Controller), or with nothing wired the object it sits on. Kind is Player, NPC, Prop, Vehicle or Other; SteamId only a player has; Owner is the player a prop belongs to. With its tool's right click it reads another prop of yours instead. |
| [Damage Sensor](detection.md#damage-sensor) | Hit pulses when the prop it sits on or a prop linked to it takes damage — right click the sensor with its tool, then props of yours, to link them. Damage is the last hit, Total the sum, Position where it struck, Attacker who dealt it. Reset sets Total back to 0. |
| [Trigger](detection.md#trigger) | Watches a box standing on it. Occupied while a player, NPC or prop is inside, as its Looks for setting says; Count is how many. Entity is who came in last, Entities all of them in the order they came. Entered and Left pulse when someone comes or goes. Its tool can move the box away from the part. |
| [Water Sensor](detection.md#water-sensor) | Whether it is under water, and how far below the surface. |

## [Screens](screens.md)

| Tool | What its part does |
|---|---|
| [Display](screens.md#display) | Shows Value, or Text when Text is not empty; with two values on, Value2 below it. |
| [Text Screen](screens.md#text-screen) | Shows Text in lines; <br> or a newline starts the next one. While Text is empty, the text set in its tool. Color and Background are RGB 0-1; unconnected uses the screen's own. |
| [Screen](screens.md#screen) | Shows a layout of texts, boxes, bars, circles and lines. Every property of a shape can follow a wire input. Pressing use on it is a touch: TouchX and TouchY say where, in the layout's units, Touched pulses, Touching stays on while held, Toucher names who. |
| [Oscilloscope](screens.md#oscilloscope) | Draws a glowing trace of the point X, Y (-1 to 1 each, 0 in the middle) over the last seconds, like Wiremod's oscilloscope. While Pause is true the trace stands still. |
| [Chip Screen](screens.md#chip-screen) | Shows the pictures a chip draws with its Render library. Wire Link into a Screen input of the chip, or place the screen on the chip or the chip on the screen: the chip shows a picture with screen:Show( Render.Frame() ) and hears a touch with screen.Touched. 512 by 384 units, shapes, lines and text; only what changed in a picture crosses the network. Pressing use on it is a touch. |

## [Visuals](visuals.md)

| Tool | What its part does |
|---|---|
| [Lamp](visuals.md#lamp) | Lights up while On. Color is RGB 0-1; unconnected uses the lamp's own color. |
| [Indicator](visuals.md#indicator) | A small light that fades between two colors as Value goes from 0 to 1. A wired Color (RGB 0-1) takes the place of the second one. Casts no light. |
| [HUD Indicator](visuals.md#hud-indicator) | Shows Value, or Text when Text is not empty, on the screen of the player who placed it, and of whoever sits in a seat of the same contraption. Its tool gives the value a unit, decimals, a colour and a bar. |
| [Colorer](visuals.md#colorer) | Tints a prop. Color is RGB 0-1, Alpha 0-1. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to, and gives it its own colour back when it leaves. Set to paint along a beam, it paints the prop of yours its beam ends on at every Fire pulse instead, and that colour stays. |
| [Materializer](visuals.md#materializer) | Gives a prop the material picked in its tool, or the one named in Material, a .vmat path such as materials/dev/black_grid_8.vmat; empty gives it its own back. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Set to paint along a beam, it gives the material to the prop of yours its beam ends on at every Paint pulse instead, and it stays. |
| [Cam Controller](visuals.md#cam-controller) | While On, moves the view of whoever sits in a seat of the same contraption to Position, looking along Direction, like Wiremod's Cam Controller; with no seat on it, its owner's view. Unwired, it looks out of its own face. FOV above 0 sets the field of view. |
| [Trail](visuals.md#trail) | Draws a trail behind itself wherever it moves. Unwired it is on, in the colour, length and width it was placed with; On switches it, Color is RGB 0-1, Length is seconds, Width is in units. |
| [Decal Painter](visuals.md#decal-painter) | Paints its decal where its beam ends on every Paint pulse, at most ten a second: on the map or on a prop of yours, never on a player. It keeps its newest decals and takes the oldest away; Clear takes all of them. Count is how many there are. |

## [Physics](physics.md)

| Tool | What its part does |
|---|---|
| [Thruster](physics.md#thruster) | Pushes what it is attached to into the surface it was placed on. Force is -1..1 of its strength. |
| [Vector Thruster](physics.md#vector-thruster) | Pushes what it is attached to along the Force vector, scaled by its strength and by Mul. |
| [Freezer](physics.md#freezer) | Freezes a prop while Freeze is true. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Set to the whole contraption, it freezes everything joined to that prop that is yours. |
| [Forcer](physics.md#forcer) | Pushes whatever is in front of it. Force is -1..1 of its strength; negative pulls. Length above 0 reaches that far instead of the range it was placed with. Its tool sets whether it pushes at the point its beam ends on or through the middle, and whether it recoils. |
| [Explosive](physics.md#explosive) | Explodes when Detonate turns true, and is gone. Damage counts as its owner's: the server's PvP rule applies. Set to chain reaction in its tool, an explosion that reaches it sets it off too. |
| [Weight](physics.md#weight) | Sets the mass of a prop of yours, in kg, while Weight is above 0; 0 gives the prop its own mass back. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Mass is what the prop weighs now. |
| [Gimbal](physics.md#gimbal) | While On, turns itself so its top points at Target — and with it the parts placed on it, such as a turret. With a turn speed set in its tool it turns that fast and no faster; OnTarget is true once it points there. |
| [Grabber](physics.md#grabber) | Welds the prop in front of it to itself while Grab is true and lets go when it turns false: the hand of a crane or a claw. Only props you may edit, never a player. Its tool can take gravity off what it holds. |
| [Teleporter](physics.md#teleporter) | Moves the prop it sits on, with everything joined to it, to Position when Teleport pulses, and with Angles wired turns it to those angles. Only props of yours. Ready is false while it rests after a jump; Teleported pulses when it has moved, Failed when a jump was refused. Acts on the entity wired to Entity instead of the prop it sits on. |
| [Prop Spawner](physics.md#prop-spawner) | Spawns a copy of the prop it sits on when Spawn pulses, like Wiremod's Prop Spawner: above itself, or at Position when that is wired. Only props of yours are copied. The copies are your props; they go with the part, on Clear, and after the seconds set in the tool. |
| [Wheel](physics.md#wheel) | A wheel on an axle, joined to the prop it was placed on. Throttle is -1..1 of its speed, Brake holds it, Steer is -1..1 of its steer angle. RPM is how fast it turns. |
| [Hoverball](physics.md#hoverball) | Holds what it is attached to at a height while On, like Wiremod's hoverball: gravity does not pull on it then. It holds the height it has when it is switched on, Climb moves that height up and down, and a new Target is the height itself, in world units. Height is where it is, Target the height it holds. |
| [Clutch](physics.md#clutch) | Friction against turning between the prop it sits on and the prop it is linked to with its tool's right click, like Wiremod's clutch. A Grip of 0 lets the two turn freely against each other, 1 holds them with all its strength; nothing holds where they are. Placed on the world it brakes the linked prop. Slip is how fast the two turn against each other. |

## [Advanced](advanced.md)

| Tool | What its part does |
|---|---|
| [Sandbox Link](advanced.md#sandbox-link) | Sandbox's own parts (thruster, wheel, motor, hoverball, hydraulic, light, emitter, dynamite, TV, button, seat) take FluxWire's wires directly: point the Wire tool at one and its Sandbox inputs and outputs are its ports, with the part itself as the output Entity. This tool places a Signal Bridge for everything else, to connect with Sandbox's own Wire tool. |

## [Other](other.md)

| Tool | What its part does |
|---|---|
| [Turret](other.md#turret) | Fires along its barrel while Fire is true, at the rate, damage and spread set when it was placed; Shoot fires once per pulse, no faster than that rate. Damage counts as its owner's: the server's PvP rule applies. Fired pulses with every shot; HitEntity and HitPos are what and where its last shot hit. |
| [Igniter](other.md#igniter) | Sets fire to what is in front of it when Ignite turns true: a prop, an NPC or a vehicle, never a player. What burns already goes on burning. An Extinguish pulse puts out what is in front of it. With a burn time set in its tool it puts its own fire out after that long. |
| [Sound Emitter](other.md#sound-emitter) | Plays its sound once on every Play pulse, and over and over while On is true; Stop ends it. Pitch 1 is normal. A text wired to Sound names another of the game's sound events, such as sounds/error.sound, in place of the one picked in its tool. Duration is the sound's length in seconds, Playing is true while it is heard. |
| [User](other.md#user) | Presses what is in front of it — a button, a door — while Fire is true, as a player holding Use. Seats only take players. |
