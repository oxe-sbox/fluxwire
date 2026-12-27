# FluxWire

Logic you wire together in [s&box](https://sbox.game) Sandbox: buttons, gates, sensors, thrusters, screens, and chips you program in Lua. Inspired by [Wiremod](https://github.com/wiremod/wire) and [StarfallEx](https://github.com/thegrb93/StarfallEx) for Garry's Mod.

![A workbench with FluxWire parts wired together](images/bench.jpg)

> [!WARNING]
> FluxWire is an experimental build. Names of ports may still change between updates, so a contraption saved with one build may need new wires after the next.

## Get it

Subscribe to [FluxWire (EXPERIMENTAL)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845856036) on the Steam Workshop and start Sandbox. The tools are in the spawn menu, on the tab **FluxWire**.

New here? [Getting started](docs/getting-started.md) takes you from an empty map to a lamp that a button switches.

## What is in it

| | |
|---|---|
| ![Gates on a wall, wired](images/gates-close.jpg) | **Gates and typed wires.** More than 140 gates for math, logic, comparison, bits, selection, vectors, text, time, memory, entities and arrays. A wire carries a number, a boolean, a text, a vector, a trigger, an entity or an array, and a chain of gates settles within one tick. [All gates](docs/gates.md) |
| ![The FluxWire tab of the spawn menu with ten tool pages](images/spawnmenu.jpg) | **More than fifty tools.** Buttons, keys and keypads, rangers and other sensors, displays and screens, lamps, thrusters, wheels, hoverballs, turrets and more. Each tool's page shows the part's ports, its models and its settings. [All tools](docs/tools/README.md) |
| ![Chips with screens and holograms](images/chips.jpg) | **The Lua chip.** Write a script in the chip editor and place it: the script declares its own inputs and outputs, and from then on the chip is a part like any other. It reads and moves the world, draws on screens, makes holograms and sounds, and hears the game's events. [The Chip](docs/chip/README.md) |
| ![The schematic of a circuit](images/schematic.jpg) | **See what a circuit does.** A card on every part with its ports and live values, a Debugger that keeps values on your screen, and a Schematic that draws a part's whole circuit. [Wiring](docs/wiring.md) |

## Documentation

| Page | What it covers |
|---|---|
| [Getting started](docs/getting-started.md) | The FluxWire tab, placing parts, a first wire |
| [Wiring](docs/wiring.md) | The Wire tool, port types, the Debugger and the Schematic |
| [Tools](docs/tools/README.md) | Every tool with its ports, settings and models |
| [Gates](docs/gates.md) | Every gate of the Gate tool |
| [The Chip](docs/chip/README.md) | Writing scripts: the editor, ports, events, tasks, the world |
| [The chip's language](docs/chip/language.md) | Lua 5.1 with shortcuts from Luau: what is there and what is not |
| [Chip cookbook](docs/chip/cookbook.md) | Short scripts for common jobs |
| [Chip examples](docs/chip/examples/README.md) | The example scripts that come with the addon |
| [Chip reference](docs/chip/reference/README.md) | Every library, type, event and enum |
| [Hosting](docs/hosting.md) | Limits, what a host can switch off, the admin window |
| [Questions](docs/faq.md) | Short answers |

The pages for tools, gates, the chip reference and the examples are generated from the addon itself, so they say what the build on the Workshop does.

## Bugs and ideas

Open an [issue](https://github.com/oxe-sbox/fluxwire/issues) here. Say what you built, what you expected and what happened; a chip's script or a screenshot of the part's card helps.

## Source

The addon's source code is not public. This repository holds its documentation.
