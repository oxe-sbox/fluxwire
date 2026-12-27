# FAQ

Short answers to questions that come up often.
Each answer links to the page with the details.

## What does "EXPERIMENTAL" mean?

FluxWire is still changing. Names of ports may change between updates, so a contraption saved with one build may need new wires after the next. There is no version number yet.

## Does Sandbox's Duplicator work with FluxWire?

Yes. The Duplicator copies a contraption with its wires. A part copied without the part at the other end of a wire comes up without that wire.

A chip you copy from another player comes up blank. Its script was not yours to copy.

## Does undo work?

Yes. Every part you place and every wire action is one entry in Sandbox's undo. Wiring many inputs with one click is one entry too.

## Why is a tool greyed out?

The game's current version cannot load that tool's part. The tool reads "Needs a newer version of s&box. This one does not load the part." and a click on it picks nothing. Right now no tool is greyed out.

## Why is a setting dimmed?

It does nothing right now. On the Wire tool's page, **Custom colour** is dimmed while **Colour** is **By Type**.

## Why can't I place a part?

| You read | Why |
|---|---|
| "{part}: limit of {max} reached" | The server allows each player a number of this part. |
| "Part limit reached" | The server allows each player a number of parts in total. |
| "{part}: switched off on this server" | The host set this part's limit to 0. |
| "This server does not let you place chips" | Only admins place chips until the host sets **Who may place chips** to **Everyone**. |
| "This server does not let you place turrets, explosives and igniters" | The host reserved them. |
| "Too fast — FluxWire ignored some of your actions." | The server limits how many parts you place and how many wires you make per second. |
| "FluxWire is in lockdown: only trusted players may build right now." | Staff switched the lockdown on. What you built keeps running. |
| "You are banned from FluxWire on this server for now." | Staff banned you from FluxWire. You can still play. |

## Why can't I wire into someone else's part?

You wire and change only your own parts and props, unless the host switched **Only owners may edit** off. Admins always may. See [Hosting](hosting.md).

## Why do two ports not connect?

Their types do not fit. Number and Bool convert into each other. Every other type needs the same type at the other end. The Wire tool names a gate that converts. See [Wiring](wiring.md#what-connects).

## Why does a call in my chip answer `Failure.NotAllowed`?

The call belongs to a chip library that the host has not opened for you. Every library has its own switch: for nobody, for admins or for everyone. The call answers `nil` and `Failure.NotAllowed` instead of stopping the chip, and the chip's console says which library is switched off. Spawning props, holograms, particle emitters, entities and weapons, and moving or healing players, are for admins only until the host opens them.

## Why does my chip say "not started"?

Your chips together have used too much of the host's time. Each player's chips may take a tenth of it. Wait a moment and upload the script again.

## Why did my chip stop?

A chip over its budget stops and says why. There are three step budgets:

- the steps one chip may take per tick,
- the steps all your chips share. Over it your heaviest chip stops.
- the steps all chips on the server share. Over it the heaviest chip of the player who uses most stops.

Each chip also has a memory limit. Upload the script again to start a stopped chip. A chip that staff stopped also starts again when its script is uploaded anew.

## Why did my circuits pause?

Your circuits needed more evaluations per tick than the server gives each player, for several seconds in a row. They pause for a short time and run again by themselves. You are told both times. Staff can also pause your circuits. Then they stay paused until staff lets them run.

## How do I keep my frame rate up on a full server?

The FluxWire settings window has a **Performance** group under **Yours**:

| Setting | What it does |
|---|---|
| **Hide wires beyond** | Wires farther away than this are not drawn on your machine. |
| **Draw at most this many wires** | Over this many, the farthest wires are left out. |
| **Draw chip screens up to** | A Chip Screen farther away keeps the picture it has. |

Open the window from the context menu: **FluxWire**, **Settings…**.

## Can other players read my chip's script?

Other players see your chip's name and ports, not its text. The host and admins may read it when the server allows that, and you are told each time.

## Do chips have coroutines?

No. Chips have no coroutine library. Tasks take its place: `task.spawn`, `task.wait` and `task.delay`. See [Chip](chip/README.md).

## Does FluxWire work with Sandbox's own parts?

Yes. Point the Wire tool at a Sandbox thruster, wheel, light, seat and more, and its inputs and outputs show as ports. See [Wiring](wiring.md#sandboxs-own-parts).

## Where is the source code?

It is not public. This repository holds the documentation only.

## Where do I report a bug?

Open an issue in the Issues tab of this repository. Say what you did, what you expected and what happened. A screenshot of the part's card helps.

## Known limits

- Chips have no coroutine library. Tasks take its place.
- A part the game's current version cannot load is greyed out in the tool list. Right now that is none.
- A chip that staff stopped starts again only when its script is uploaded anew.
