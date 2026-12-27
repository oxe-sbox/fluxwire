# Gates

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

The 145 gates of the Gate tool, by the categories of its list. A gate has no settings: it computes its outputs from its inputs, and a chain of gates settles within one tick. Number and Bool wires convert into each other; every other type must match.

![A field of gates, wired](../images/gates-field.jpg)

[Math](#math) · [Logic](#logic) · [Compare](#compare) · [Bitwise](#bitwise) · [Select](#select) · [Vector](#vector) · [String](#string) · [Time](#time) · [Memory](#memory) · [Edge](#edge) · [Entity](#entity) · [Array](#array)

## Math

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Add** | `A` Number, `B` Number | `Out` Number | A + B |
| **Subtract** | `A` Number, `B` Number | `Out` Number | A - B |
| **Multiply** | `A` Number, `B` Number | `Out` Number | A * B |
| **Divide** | `A` Number, `B` Number | `Out` Number | A / B. Dividing by zero gives 0. |
| **Modulo** | `A` Number, `B` Number | `Out` Number | A mod B, result has the sign of B. B = 0 gives 0. |
| **Power** | `A` Number, `B` Number | `Out` Number | A raised to B. |
| **Min** | `A` Number, `B` Number | `Out` Number | The smaller of A and B. |
| **Max** | `A` Number, `B` Number | `Out` Number | The larger of A and B. |
| **Negate** | `A` Number | `Out` Number | -A |
| **Absolute** | `A` Number | `Out` Number | \|A\| |
| **Square Root** | `A` Number | `Out` Number | Square root of A. Negative A gives 0. |
| **Floor** | `A` Number | `Out` Number | A rounded down. |
| **Ceil** | `A` Number | `Out` Number | A rounded up. |
| **Round** | `A` Number | `Out` Number | A rounded to the nearest integer, halves away from zero. |
| **Sine** | `A` Number | `Out` Number | Sine of A in degrees. |
| **Cosine** | `A` Number | `Out` Number | Cosine of A in degrees. |
| **Clamp** | `Value` Number, `Min` Number, `Max` Number | `Out` Number | Value limited to Min..Max. If Min > Max they are swapped. |
| **Random** | `Generate` Trigger, `Min` Number, `Max` Number | `Out` Number | On each Generate pulse, outputs a random number in Min..Max. |
| **Average** | `A` Number, `B` Number | `Out` Number | (A + B) / 2 |
| **Atan2** | `A` Number, `B` Number | `Out` Number | Angle in degrees of the point with X = B and Y = A. |
| **Angle Difference** | `A` Number, `B` Number | `Out` Number | Shortest turn from B to A in degrees, -180..180. |
| **Tangent** | `A` Number | `Out` Number | Tangent of A in degrees. |
| **Arc Sine** | `A` Number | `Out` Number | Angle in degrees whose sine is A. A is limited to -1..1. |
| **Arc Cosine** | `A` Number | `Out` Number | Angle in degrees whose cosine is A. A is limited to -1..1. |
| **Arc Tangent** | `A` Number | `Out` Number | Angle in degrees whose tangent is A. |
| **Exp** | `A` Number | `Out` Number | e raised to A. |
| **Natural Log** | `A` Number | `Out` Number | Natural logarithm of A. A ≤ 0 gives 0. |
| **Log 10** | `A` Number | `Out` Number | Base-10 logarithm of A. A ≤ 0 gives 0. |
| **Sign** | `A` Number | `Out` Number | -1 for negative A, 1 for positive, 0 for zero. |
| **Lerp** | `A` Number, `B` Number, `T` Number | `Out` Number | A blended towards B by T: T = 0 gives A, T = 1 gives B. |
| **Map Range** | `Value` Number, `InMin` Number, `InMax` Number, `OutMin` Number, `OutMax` Number | `Out` Number | Value moved from the range InMin..InMax to OutMin..OutMax. An empty input range gives OutMin. |
| **Degrees to Radians** | `A` Number | `Out` Number | A in degrees as radians, for a formula that wants radians. The trigonometry gates take degrees. |
| **Radians to Degrees** | `A` Number | `Out` Number | A in radians as degrees. |
| **Quadratic Formula** | `A` Number, `B` Number, `C` Number | `X1` Number, `X2` Number, `Real` Bool | Solves A·x² + B·x + C = 0. X1 is the larger solution, X2 the smaller; Real is false and both are 0 when there is none. |
| **Units to Metric** | `Units` Number | `Meters` Number, `Feet` Number, `Kmh` Number, `Mph` Number | A length in the game's units (inches) as meters and feet, and a speed in units a second as km/h and mph. |
| **Metric to Units** | `Meters` Number, `Kmh` Number | `Units` Number, `UnitsPerSecond` Number | Meters as the game's units (inches), and km/h as units a second. |
| **Delta** | `In` Number | `Out` Number | How much In changed since it last changed. |

## Logic

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **AND** | `A` Bool, `B` Bool | `Out` Bool | AND of A and B. |
| **OR** | `A` Bool, `B` Bool | `Out` Bool | OR of A and B. |
| **XOR** | `A` Bool, `B` Bool | `Out` Bool | XOR of A and B. |
| **NAND** | `A` Bool, `B` Bool | `Out` Bool | NAND of A and B. |
| **NOR** | `A` Bool, `B` Bool | `Out` Bool | NOR of A and B. |
| **XNOR** | `A` Bool, `B` Bool | `Out` Bool | XNOR of A and B. |
| **NOT** | `A` Bool | `Out` Bool | True when A is false. |

## Compare

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Equal** | `A` Number, `B` Number | `Out` Bool | A = B |
| **Not Equal** | `A` Number, `B` Number | `Out` Bool | A ≠ B |
| **Less** | `A` Number, `B` Number | `Out` Bool | A < B |
| **Less or Equal** | `A` Number, `B` Number | `Out` Bool | A ≤ B |
| **Greater** | `A` Number, `B` Number | `Out` Bool | A > B |
| **Greater or Equal** | `A` Number, `B` Number | `Out` Bool | A ≥ B |
| **In Range** | `Value` Number, `Min` Number, `Max` Number | `Out` Bool | True while Value is between Min and Max, ends included. |
| **Nearly Equal** | `A` Number, `B` Number, `Tolerance` Number | `Out` Bool | True while A and B differ by no more than Tolerance. |

## Bitwise

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Bit AND** | `A` Number, `B` Number | `Out` Number | Bits set in both A and B. |
| **Bit OR** | `A` Number, `B` Number | `Out` Number | Bits set in A or B. |
| **Bit XOR** | `A` Number, `B` Number | `Out` Number | Bits set in exactly one of A and B. |
| **Shift Left** | `A` Number, `B` Number | `Out` Number | A shifted left by B bits (0-31). |
| **Shift Right** | `A` Number, `B` Number | `Out` Number | A shifted right by B bits (0-31), keeping the sign. |
| **Bit NOT** | `A` Number | `Out` Number | Every bit of A flipped. |

## Select

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **If (Number)** | `Condition` Bool, `Then` Number, `Else` Number | `Out` Number | Then while Condition is true, otherwise Else. |
| **If (Vector)** | `Condition` Bool, `Then` Vector, `Else` Vector | `Out` Vector | Then while Condition is true, otherwise Else. |
| **If (String)** | `Condition` Bool, `Then` String, `Else` String | `Out` String | Then while Condition is true, otherwise Else. |
| **Multiplexer** | `Index` Number, `A` Number, `B` Number, `C` Number, `D` Number | `Out` Number | Passes on the input chosen by Index: 0 is A, 1 is B, 2 is C, 3 is D. |
| **Demultiplexer** | `Index` Number, `In` Number | `A` Number, `B` Number, `C` Number, `D` Number | Sends In to the output chosen by Index (0 is A … 3 is D); the others are 0. |

## Vector

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Compose Vector** | `X` Number, `Y` Number, `Z` Number | `Out` Vector | Builds a vector from X, Y and Z. |
| **Split Vector** | `In` Vector | `X` Number, `Y` Number, `Z` Number | Splits a vector into X, Y and Z. |
| **Add Vectors** | `A` Vector, `B` Vector | `Out` Vector | A + B |
| **Subtract Vectors** | `A` Vector, `B` Vector | `Out` Vector | A - B |
| **Scale Vector** | `Vector` Vector, `Factor` Number | `Out` Vector | Vector multiplied by Factor. |
| **Vector Length** | `In` Vector | `Out` Number | Length of the vector. |
| **Normalize** | `In` Vector | `Out` Vector | The vector scaled to length 1. A zero vector stays zero. |
| **Dot Product** | `A` Vector, `B` Vector | `Out` Number | A · B |
| **Cross Product** | `A` Vector, `B` Vector | `Out` Vector | A × B |
| **Distance** | `A` Vector, `B` Vector | `Out` Number | Distance between A and B. |
| **Negate Vector** | `In` Vector | `Out` Vector | The vector pointing the opposite way. |
| **Lerp Vectors** | `A` Vector, `B` Vector, `T` Number | `Out` Vector | A blended towards B by T: T = 0 gives A, T = 1 gives B. |
| **Limit Length** | `In` Vector, `Max` Number | `Out` Vector | The vector shortened to Max if it is longer. |
| **Direction to Angles** | `Direction` Vector | `Pitch` Number, `Yaw` Number | Pitch and yaw in degrees of a direction. Pitch is positive downwards, as in the game. |
| **Angles to Direction** | `Pitch` Number, `Yaw` Number | `Direction` Vector | The direction of length 1 that Pitch and Yaw (degrees) point in. |
| **Normalize Angles** | `Angles` Vector | `Out` Vector | Pitch, yaw and roll each brought into -180..180 degrees. |
| **Angle Delta** | `A` Vector, `B` Vector | `Out` Vector | The shortest turn from B to A, for pitch, yaw and roll each, -180..180 degrees. |
| **Angles to Axes** | `Angles` Vector | `Forward` Vector, `Right` Vector, `Up` Vector | The directions of length 1 that something turned by pitch, yaw and roll (degrees) has as forward, right and up. |

## String

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Concatenate** | `A` String, `B` String | `Out` String | A followed by B. |
| **Length** | `In` String | `Out` Number | Number of characters. |
| **Upper Case** | `In` String | `Out` String | In converted to upper case. |
| **Lower Case** | `In` String | `Out` String | In converted to lower case. |
| **Equal** | `A` String, `B` String | `Out` Bool | True when A and B are identical (case-sensitive). |
| **Number to String** | `Value` Number, `Decimals` Number | `Out` String | Value formatted with up to Decimals decimal places (0-6). |
| **Substring** | `In` String, `Start` Number, `Length` Number | `Out` String | Length characters of In starting at Start (0-based). Out-of-range parts are cut. |
| **Contains** | `In` String, `Search` String | `Out` Bool | True when In contains Search (case-sensitive). An empty Search is always found. |
| **Find** | `In` String, `Search` String | `Out` Number | Position of the first Search in In (0-based), or -1 when it is not there. |
| **Replace** | `In` String, `Search` String, `With` String | `Out` String | In with every Search replaced by With. An empty Search changes nothing. |
| **Trim** | `In` String | `Out` String | In without spaces at its start and end. |
| **String to Number** | `In` String | `Out` Number | The number written in In; anything that is not a number gives 0. |

## Time

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Timer** | `Run` Bool, `Reset` Trigger | `Elapsed` Number | Counts seconds while Run is true. Reset sets it back to 0. |
| **Clock** | `Enable` Bool, `Interval` Number | `Tick` Trigger | Pulses Tick every Interval seconds while Enable is true. |
| **Delay** | `In` Number, `Seconds` Number | `Out` Number | Repeats every change of In after Seconds. |
| **Pulse** | `Start` Trigger, `Seconds` Number | `Out` Bool | Out is true for Seconds after every Start pulse. A new pulse starts the time again. |
| **Smooth** | `Target` Number, `Rate` Number | `Out` Number | Out follows Target, changing by at most Rate per second. |
| **Rate of Change** | `In` Number | `Out` Number | How fast In is changing, per second. 0 while it holds still. |
| **Integrate** | `In` Number, `Reset` Trigger | `Out` Number | Adds In to Out every second, bit by bit. Reset sets Out to 0. |

## Memory

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Latch** | `Data` Number, `Store` Trigger | `Out` Number | Stores Data whenever Store pulses. |
| **Toggle** | `Toggle` Trigger, `Reset` Trigger | `Out` Bool | Flips Out on every Toggle pulse. Reset sets it false. |
| **Counter** | `Increment` Trigger, `Decrement` Trigger, `Reset` Trigger | `Count` Number | Counts Increment and Decrement pulses. Reset sets it to 0. |
| **Sample & Hold** | `In` Number, `Hold` Bool | `Out` Number | Follows In while Hold is false, keeps the last value while Hold is true. |
| **SR Latch** | `Set` Bool, `Reset` Bool | `Out` Bool | Out turns true on Set and false on Reset, and stays that way. Reset wins if both are true. |
| **RAM** | `Address` Number, `Data` Number, `Write` Trigger, `Clear` Trigger | `Out` Number | 64 numbered cells. A Write pulse stores Data at Address; Out always shows the cell at Address. Clear empties all. |
| **Min / Max** | `In` Number, `Reset` Trigger | `Min` Number, `Max` Number | The smallest and largest value In has had since the last Reset. |

## Edge

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Rising Edge** | `In` Bool | `Pulse` Trigger | Pulses when In turns true. |
| **Falling Edge** | `In` Bool | `Pulse` Trigger | Pulses when In turns false. |
| **On Change** | `In` Number | `Pulse` Trigger | Pulses whenever In changes. |

## Entity

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Entity Owner** | `Entity` Entity | `Owner` Entity | The player a prop or an NPC belongs to. Nothing for a player, and for what nobody owns. |
| **Self** |  | `Self` Entity, `Owner` Entity | Self is the prop this gate sits on; nothing on the map. Owner is the player who placed the gate. |
| **Entity Kind** | `Entity` Entity | `IsPlayer` Bool, `IsNpc` Bool, `IsProp` Bool, `IsVehicle` Bool, `Kind` String, `Valid` Bool | What the entity is. Kind is Player, NPC, Prop, Vehicle or Other as text; Valid is true while there is a thing at all. |
| **Entity Filter** | `Entity` Entity | `Player` Entity, `Npc` Entity, `Prop` Entity, `Vehicle` Entity | Hands the entity on at the output of its kind and nothing at the others: a finder that looks for everything, sorted into players, NPCs, props and vehicles. |
| **Entity Name** | `Entity` Entity | `Name` String, `SteamId` String | A player's name, an NPC's or an object's. SteamId only a player has. |
| **Entity Position** | `Entity` Entity | `Position` Vector, `Angles` Vector | Where the entity is and how it is turned: Angles are pitch, yaw and roll in degrees, a player's are where they look. |
| **Entity Velocity** | `Entity` Entity | `Velocity` Vector, `Speed` Number | Where the entity moves and how fast, in units a second. |
| **Entity Health** | `Entity` Entity | `Health` Number, `MaxHealth` Number, `Armor` Number, `Alive` Bool | Health of a player, an NPC or a prop that can break. Armor only a player has. Alive is true while health is above 0. |
| **Entity Aim** | `Entity` Entity | `EyePosition` Vector, `AimDirection` Vector | The eyes of a player or an NPC and the direction they look in; zero for objects. |
| **Entity Body** | `Entity` Entity | `Mass` Number, `Frozen` Bool, `Model` String | A prop's mass in kg, whether it is frozen, and the path of its model. Players have neither mass nor model path. |
| **Server Info** |  | `Name` String, `Map` String, `MaxPlayers` Number, `Gravity` Vector | The server's name, its map, how many players it takes, and the gravity of its world in units a second squared. |
| **Players** |  | `Players` Array, `Count` Number | Everyone on the server as an array of entities, in the order they joined. |
| **Nearest Entity** | `Array` Array, `Position` Vector | `Entity` Entity, `Distance` Number, `Index` Number | The entity of the array that is closest to Position. Index is its place in the array, 0 for an array without entities. |
| **Entity Array Filter** | `Array` Array | `Players` Array, `Npcs` Array, `Props` Array, `Vehicles` Array | Sorts the entities of an array by kind: one array each for players, NPCs, props and vehicles. |
| **Same Entity** | `A` Entity, `B` Entity | `Out` Bool | True while A and B are the same thing. Nothing on either side is never the same. |
| **Entity Select** | `UseB` Bool, `A` Entity, `B` Entity | `Out` Entity | B while UseB is true, else A. |
| **Entity Latch** | `In` Entity, `Store` Trigger, `Clear` Trigger | `Out` Entity | Keeps the entity that was on In when Store pulsed. Clear forgets it. |

## Array

| Gate | Inputs | Outputs | What it does |
|---|---|---|---|
| **Number Array** | `A` Number, `B` Number, `C` Number, `D` Number, `E` Number, `F` Number, `G` Number, `H` Number | `Out` Array, `Count` Number | Makes an array of its wired inputs, A first. An input without a wire is no element. |
| **String Array** | `A` String, `B` String, `C` String, `D` String, `E` String, `F` String, `G` String, `H` String | `Out` Array, `Count` Number | Makes an array of its wired inputs, A first. An input without a wire is no element. |
| **Vector Array** | `A` Vector, `B` Vector, `C` Vector, `D` Vector, `E` Vector, `F` Vector, `G` Vector, `H` Vector | `Out` Array, `Count` Number | Makes an array of its wired inputs, A first. An input without a wire is no element. |
| **Entity Array** | `A` Entity, `B` Entity, `C` Entity, `D` Entity, `E` Entity, `F` Entity, `G` Entity, `H` Entity | `Out` Array, `Count` Number | Makes an array of its wired inputs, A first. An input without a wire is no element. |
| **Array Get (Number)** | `Array` Array, `Index` Number | `Value` Number, `Valid` Bool | The element at Index; 1 is the first. Valid is false when there is none there, or one of another type. |
| **Array Get (String)** | `Array` Array, `Index` Number | `Value` String, `Valid` Bool | The element at Index; 1 is the first. Valid is false when there is none there, or one of another type. |
| **Array Get (Vector)** | `Array` Array, `Index` Number | `Value` Vector, `Valid` Bool | The element at Index; 1 is the first. Valid is false when there is none there, or one of another type. |
| **Array Get (Entity)** | `Array` Array, `Index` Number | `Value` Entity, `Valid` Bool | The element at Index; 1 is the first. Valid is false when there is none there, or one of another type. |
| **Array Find (Number)** | `Array` Array, `Value` Number | `Index` Number, `Found` Bool | Where Value stands in the array: Index is its first position, 0 when it is not in there. |
| **Array Find (String)** | `Array` Array, `Value` String | `Index` Number, `Found` Bool | Where Value stands in the array: Index is its first position, 0 when it is not in there. |
| **Array Find (Entity)** | `Array` Array, `Value` Entity | `Index` Number, `Found` Bool | Where Value stands in the array: Index is its first position, 0 when it is not in there. |
| **Array Count** | `Array` Array | `Count` Number, `Empty` Bool | How many elements the array holds. Empty is true for none. |
| **Array Join** | `A` Array, `B` Array | `Out` Array, `Count` Number | A followed by B as one array. What goes beyond 64 elements is cut off. |
| **Array Slice** | `Array` Array, `From` Number, `Count` Number | `Out` Array, `Count` Number | Count elements of the array, starting at From. From 1 is the first element. |
| **Array Sum** | `Array` Array | `Sum` Number, `Min` Number, `Max` Number, `Average` Number, `Count` Number | Adds up the numbers in the array and tells the smallest, the largest and their average. Elements that are no numbers are left out; Count says how many counted. |
| **Array to Text** | `Array` Array, `Separator` String | `Text` String | The elements written one after another, Separator between them: a list of names for a Text Screen. |
| **Text to Array** | `Text` String, `Separator` String | `Out` Array, `Count` Number | Cuts Text at every Separator into an array of texts. Without a separator every character is an element. |
| **Entity List** | `Entity` Entity, `Add` Trigger, `Remove` Trigger, `Clear` Trigger | `Entities` Array, `Count` Number | A list of entities that is kept: Add puts the wired entity on it once, Remove takes it off, Clear empties it. Up to 64; what is gone from the world stays until removed or cleared. |
