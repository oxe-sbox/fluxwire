# Wiring

This page covers the Wire tool, the port types and what connects to what.
It ends with the two tools that show you what a circuit is doing: the Debugger and the Schematic.

![A desk full of parts, wired up with wires of several colours](../images/desk.jpg)

## The basics

- A wire runs from an **output** to an **input**. You may click either end first.
- An input holds one wire. A new wire into an input that already has one replaces it.
- An output can feed any number of inputs.
- A chain of gates settles within one tick.
- An input without a wire reads a default. The Lamp's `Brightness` is 1 while nothing is wired to it.
- A wire goes away when the part at either end goes away.

The Wire tool is the first of the three buttons on top of the tool list in the FluxWire tab.

## What the mouse and keys do

The hints on a part's card and at the top left of your screen always show the keys you have bound. The tables below name Sandbox's default keys: `Shift` is the run key, `Alt` the walk key, `R` reload, and the middle mouse button opens the tool menu.

Aim at a part and its card lists the ports. One port is picked. Scroll to pick another.

### Nothing started yet

| Input | On | What it does |
|---|---|---|
| Scroll | a part | **Pick port** |
| Left click | a port | **Start wire here** |
| Left click | a group of ports | Opens the group and shows its ports |
| Left click | a prop of yours | **Wire this object as an Entity** |
| `Shift` + left click | an input | Starts picking several inputs |
| `Alt` + left click | a part with inputs | Picks all inputs of this part |
| `R` | a wired input | **Remove this wire** |
| `R` | an output | **Remove wires from here**: every wire that leaves this output |
| Right click | a wired input | **Restyle this wire: colour, width, visibility**: the wire takes the look set on the tool's page |
| `Alt` + right click | a wired input | Takes this wire's look: the tool's page takes the look of that wire |
| Middle mouse button | anywhere | Switches to the **Debugger** |

Some parts have many ports of one sort. Their card shows them as one line with a count. Left click the line to see the ports. The group stays open while you aim at that part.

### One end clicked

The tool's text reads "Wiring {port}: click an input, or click elsewhere to add a corner ({corners}/{max})", or "click an output" when you started at an input. The card of the next part lists only the other kind of port. Ports that cannot take the wire are dimmed.

| Input | On | What it does |
|---|---|---|
| Scroll | a part | **Pick port** |
| Left click | a part | **Connect** |
| Left click | anything that is not a part | Adds a corner |
| `Shift` + left click | another part, while an output is waiting | Wires every output of the first part to the input of the same name on this part |
| `R` | anywhere | **Undo corner**: takes the last corner back |
| Right click | anywhere | **Cancel** |

### Several inputs picked

The tool's text reads "{count} inputs picked: click an output to wire them all, or more inputs to add or drop them".

| Input | On | What it does |
|---|---|---|
| Left click | an input | **Pick or drop this input** |
| Left click | an output | **Wire all picked inputs here** |
| `Alt` + left click | a part | Picks all inputs of this part. A second click on a part that is fully picked drops them. |
| `R` | anywhere | **Drop last input** |
| Right click | anywhere | **Cancel** |

## Corners

While a wire is waiting for its second end, click a wall, the floor or a prop to put a corner there. The corner lies on the surface. A wire takes up to 16 corners.

<!-- picture to come: ![The Wire tool with one end clicked and three corners placed along a wall](../images/wire-corners.jpg) -->

Corners belong to the part at the input end of the wire and move with it.

## Many wires with one click

| You want | Do this |
|---|---|
| One output into several inputs | Hold `Shift` and click the first input. Click more inputs to add them, or a picked one to drop it. Then click the output. |
| One output into every input of a part | Hold `Alt` and click the part. Then click the output. |
| Every output of a part into the inputs of the same name on another part | Start a wire at any output of the first part. Hold `Shift` and click the second part. |

If you already started a wire at an input, that input becomes the first one picked. One click wires up to 32 inputs. Inputs whose type does not take the output stay unwired, and the tool tells you how many.

Names match without regard to upper and lower case. If no name matches, the tool says "No output there has the name of an input here."

Each of these is one entry in Sandbox's undo.

## Port types

Every port has a type, and every type has a colour. Port chips, card rows and wires use it.

| Type | Colour | What it carries |
|---|---|---|
| Number | blue | A number. |
| Bool | red | True or false. |
| Vector | yellow | Three numbers: a position, a direction or a colour. |
| String | purple | Text. |
| Trigger | green | A pulse. The part at the input reacts to every pulse. |
| Entity | pink | Something in the world: a player, a prop, an NPC. |
| Array | turquoise | A list of values, also of mixed types. |

## What connects

| Output | Fits these inputs |
|---|---|
| Number | Number, Bool |
| Bool | Bool, Number |
| Vector | Vector |
| String | String |
| Trigger | Trigger |
| Entity | Entity |
| Array | Array |
| Link | Link, Entity |
| Link of a Chip Screen | Link, Entity, Screen |

Number and Bool convert into each other. Everything else must match exactly.

When two ports do not fit, the tool says so and names a way out:

| Case | What the tool tells you |
|---|---|
| Two different value types | "Convert it with a gate in between." |
| A Trigger output into a value input | "A Toggle, Counter or Latch gate turns pulses into a value." |
| A value output into a Trigger input | "A Rising Edge gate turns a value into a pulse." |
| Something other than a part's Link into a Link input | "A Link input takes only the Link output of a FluxWire part." |
| Something other than a Chip Screen's Link into a Screen input | "A Screen input takes only the Link output of a Chip Screen." |

A wire is also refused for these reasons:

| Reason | Detail |
|---|---|
| The part is not yours | You wire and change only your own parts and props. A host can lift this, see [Hosting](hosting.md). |
| "Wire limit reached" | The server allows each player a number of wires. |
| "Too fast — FluxWire ignored some of your actions." | The server limits wire actions per second. |
| "Only an object of yours can be wired as an Entity" | The prop you clicked belongs to someone else. |

## Link ports

Every part has a `Link` output, the last one in its list. It stands for the part itself. Wire it into a chip and the chip has the part and sets its inputs by name. A Link output also goes into any Entity input.

## Entity ports

An Entity wire carries a thing in the world. Sensors give out what they found, and the Button's `User` is the player who pressed it. Point the Wire tool at a prop of yours and left click: the wire starts on the prop itself and ends in any Entity input.

## Array ports

An Array wire carries a whole list in one wire. Array connects only to Array. The gates of the **Array** category build lists and take them apart.

## Sandbox's own parts

Point the Wire tool at one of Sandbox's own parts: a thruster, wheel, motor, hoverball, hydraulic, light, spotlight, emitter, dynamite, TV, button or seat. Its Sandbox inputs and outputs show as ports on the part itself, and a wire ends on it. Nothing extra is placed. The part must be yours, as with every wire.

## A wire's look

The Wire tool's page has a **Look** section. It applies to the wires you make from then on.

| Setting | What it does |
|---|---|
| **Colour** | **By Type** gives each kind of signal its own colour. **Custom** uses the colour below. |
| **Custom colour** | The colour for **Custom**. Dimmed while **Colour** is **By Type**. |
| **Width** | From 0.1 to 3. It starts at 0.4. |
| **Smooth curve** | Curves through the corner points instead of straight segments. |
| **Invisible** | Invisible to everyone. Shown faintly only while holding a FluxWire tool. |

To give an existing wire the look on the page, aim at its input and right click. To copy a wire's look onto the page, hold `Alt` and right click it. The tool answers "The tool has this wire's look now."

Whether you see invisible wires with a tool in hand is your own setting: **Reveal invisible wires with a tool**.

## Show the signal's direction

The Wire tool's page has a **View** section with one switch: **Show the signal's direction on wires**. Pulses of light run along every wire from the output to the input. Only you see them.

The same switch is in the FluxWire settings window and in the **FluxWire** menu of the context menu.

## The Debugger

The Debugger pins parts so their live values stay at the edge of your screen. It is the second of the three buttons on top of the tool list. With the Wire tool in hand, the middle mouse button switches to it and back.

| Input | What it does |
|---|---|
| Left click a part | **Watch this part** |
| Left click a watched part | **Stop watching** |
| `R` | **Clear all** |
| Middle mouse button | Back to the **Wire tool** |

You can watch up to 8 parts. One more makes room by dropping the oldest. The pinned cards stay on screen with any tool in hand. They hide while the spawn menu or the schematic is open.

<!-- picture to come: ![Four parts pinned by the Debugger, their cards at the right edge of the screen](../images/debugger-pins.jpg) -->

**Screen side** and **Debugger size** are in the FluxWire settings window.

## The Schematic

The Schematic shows a whole circuit as a diagram: every part a box, every wire a line. It is the third of the three buttons. Left click a part to open the diagram of the circuit it belongs to. Nothing is edited there.

![The Schematic sheet next to the circuit it shows](../images/schematic.jpg)

The sheet opens at the right of the screen. Its bar shows the number of parts and wires.

| Control | What it does |
|---|---|
| **Search part or port** | Keeps the boxes that match bright. |
| **Live** | Wires show their state: on glows, off is pale. Each line shows its value at its start. A Trigger line glows briefly after each pulse. |
| **Freeze** | Holds the values. |
| **All ports** | Shows every port. Without it a box lists only its wired ports. |
| Whole screen | The sheet fills the screen. Double-click the sheet's left edge for the same. Drag that edge to make the sheet wider or narrower. |
| Zoom bar | Zoom out, zoom in and fit. |

| Input | What it does |
|---|---|
| Click a box | Traces the part: everything that feeds it stays bright, back to the sources. The rest dims. Click it again or click the empty sheet to let go. |
| Drag | Moves the diagram. |
| Scroll | Zooms. |
| Point at a box | Its part lights up in the world. |
| `Esc`, right click, or a click outside the sheet | Closes the sheet. |

A very large circuit shows its first 120 parts, and the bar says so.
