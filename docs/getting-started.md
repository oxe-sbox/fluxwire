# Getting started

This page takes you from the Workshop page to a lamp that a button switches.
It then adds one gate and shows how to take things back.

## Install

1. Open [FluxWire (EXPERIMENTAL)](https://steamcommunity.com/sharedfiles/filedetails/?id=3845856036) on the Steam Workshop and subscribe.
2. Start s&box and start a Sandbox game.
3. Open the spawn menu (`Q` unless you bound another key). It has a new tab called **FluxWire**, next to **Tools** and **Effects**.

> [!NOTE]
> This is an experimental build. Names of ports may still change between updates, so a contraption saved with one build may need new wires after the next.

## The FluxWire tab

![The FluxWire tab with the Gate tool picked, and ten tool pages around it](../images/spawnmenu.jpg)

The left side is the tool list. The right side is the page of the tool you have picked.

### The tool list

| Part of the list | What it does |
|---|---|
| Three buttons on top | The wiring tools: **Wire**, **Debugger** and **Schematic**. The one in your hand is highlighted. |
| **Search tools…** | Narrows the list while you type. A search opens every group. |
| **Favourites** | Shows the tools you starred. It appears once you have at least one, and hides while you search. |
| Categories | **Chips & Gates**, **Input & Output**, **Detection**, **Screens**, **Visuals**, **Physics**, **Advanced** and **Other**. Each heading has a coloured dot and the number of tools in it. |

Click a heading to fold a category. The list remembers what you folded.

Every row has a star at its end. Click it to make the tool a favourite, click again to drop it.

Before you pick a tool, the right side shows a short welcome with three steps and a **Settings** card. **Open the settings** leads to the FluxWire settings window.

### A tool page

![The Button tool's page: ports on top, the placement line, model tiles and the settings sections](../images/tools/button.jpg)

A tool page reads from top to bottom:

| Area | What it shows |
|---|---|
| Head | The tool's symbol and name. The **i** tells you what the part does. |
| **Inputs** and **Outputs** | One chip per port of the part, in the colour of its type. Point at a chip to read the port's name, type and description. |
| Placement line | The part size (**XS**, **S**, **M**, **L**) and four placement buttons. |
| Sections | What you can set for this part: for example **Model**, **Behaviour**, **Light**, **Look** or **Settings**. Click a section's head to fold it. |

The size and the four placement buttons are one choice for every FluxWire tool:

| Button | What it does |
|---|---|
| **Stand parts upright** | The part stands on its edge instead of lying flat on the surface. |
| **Quarter turns** | Turns the part in steps of 90 degrees around its own axis. |
| **Weld to the prop under it** | On a prop you may change, the part holds on to it and moves with it. On at first. |
| **Freeze where nothing holds it** | On the map, or without a weld, the part stays where it was placed. Off: it falls like a loose prop. On at first. |

A part with more than one model has a **Model** section with tiles and a large preview. A setting that does nothing right now is dimmed.

## Place a Button and a Lamp

1. In the tool list, open **Input & Output** and click **Button**.
2. Close the spawn menu and aim at a surface. You see the part see-through before you place it.
3. Left click. The tool's hint at the top left of your screen reads **Place Button**.
4. Open the spawn menu again, open **Visuals** and click **Lamp**.
5. Left click on a surface near the button.

<!-- picture to come: ![A Button and a Lamp placed side by side on a table, not wired yet](../images/place-button-and-lamp.jpg) -->

To change a part you already placed, set its tool's page the way you want it and left click the part with that tool. The hint reads **Update Button** and the part takes the settings. Model and size stay as they are.

## Wire them

A wire runs from an output of one part to an input of another. The Button has an output called `On`. The Lamp has an input called `On`.

1. Open the spawn menu and click the first of the three buttons on top of the tool list: **Wire**.
2. Aim at the lamp. A card opens at the lamp and lists its ports. The input `On` is picked already. If another port is picked, scroll to `On`.

   <!-- picture to come: ![The Wire tool aimed at the lamp: the card lists the lamp's ports and On is picked](../images/wire-first-click.jpg) -->

3. Left click. The hint reads **Start wire here**.
4. Aim at the button. The card now lists only its outputs. Scroll to `On`.
5. Left click. The hint reads **Connect**.
6. Walk up to the button and press it with your use key (`E` unless you bound another key). The lamp lights while you hold the button.

<!-- picture to come: ![The finished wire between button and lamp, and the lamp lit while the button is held](../images/wire-done.jpg) -->

You can also start at the button and end at the lamp. The Wire tool takes both orders. [Wiring](wiring.md) covers corners, colours and wiring many ports at once.

## Read a part's card

Hold any FluxWire tool and aim at a part. Its card shows:

- the part's name, its category and whose part it is,
- a state: `live`, `stopped`, or what is wrong,
- **Inputs** and **Outputs**, one row per port with its colour, name, type and live value,
- an arrow on every port that has a wire, and under the picked port where its wires lead,
- the part's description and the keys the tool in your hand offers.

<!-- picture to come: ![The card of the button with the Wire tool in hand: ports, live values and the wire to the lamp](../images/hover-card.jpg) -->

With no tool in your hand you still get a small card when you look at a part from close by.

## One step further: a gate in between

A gate takes values on its inputs and puts a result on its outputs. The **Toggle** gate flips its output on every pulse. With it, one press switches the lamp on and the next press switches it off.

1. Open the spawn menu, open **Chips & Gates** and click **Gate**.
2. On the tool's page, find the **Gate** section. Type `Toggle` into **Search all gates…**, or open the **Memory** category, and click **Toggle**.
3. Left click on a surface between the button and the lamp.
4. Take the **Wire** tool. Wire the button's output `Pressed` to the gate's input `Toggle`.
5. Wire the gate's output `Out` to the lamp's input `On`. An input holds one wire, so the new wire replaces the one from the button.
6. Press the button. The lamp stays on. Press again and it goes off.

<!-- picture to come: ![Button, Toggle gate and Lamp in a row with two wires](../images/toggle-gate.jpg) -->

`Pressed` is a Trigger output: it pulses on every press. The gate's second input, `Reset`, sets `Out` to false.

Other gates fit in the same place. The **Pulse** gate (category **Time**) holds `Out` true for `Seconds` after every pulse on `Start`, so the lamp goes off by itself. [Gates](gates.md) lists them all.

> [!NOTE]
> For this one case you do not need a gate: the Button tool has a **Toggle mode** setting. The gate shows the pattern you will use everywhere else.

## Remove and undo

| You want to | Do this |
|---|---|
| Take back the last thing you did | Use Sandbox's undo (`Z` unless you bound another key). Every part you place and every wire action is one entry. |
| Remove one wire | Take the Wire tool, aim at the input the wire ends in and press reload (`R`). The hint reads **Remove this wire**. |
| Remove every wire from an output | Aim at the output and press reload. The hint reads **Remove wires from here**. |
| Stop a wire you have started | Right click. The hint reads **Cancel**. |

A wire goes away when the part at either of its ends goes away.

## Where to go next

| Page | What is in it |
|---|---|
| [Wiring](wiring.md) | The Wire tool in depth, port types, the Debugger and the Schematic. |
| [Tools](tools/README.md) | One page per tool. |
| [Gates](gates.md) | Every gate with its inputs and outputs. |
| [Chip](chip/README.md) | The programmable chip and its Lua scripts. |
| [Hosting](hosting.md) | Limits, rights and the admin window, for whoever runs the server. |
| [FAQ](faq.md) | Short answers to common questions. |

![A workbench with FluxWire parts wired up](../images/bench.jpg)
