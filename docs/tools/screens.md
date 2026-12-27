# Screens

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Display

<img src="../../images/tools/display.jpg" alt="The Display tool's page" width="300" align="right">

Shows Value, or Text when Text is not empty; with two values on, Value2 below it.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Value` | Number | Number shown while Text is empty, with the decimals set in its tool. |
| `Text` | String | Shown instead of Value when not empty; with the label, 48 characters fit. |
| `Value2` | Number | Second number, under the first while two values are on in its tool. |

**Settings**

| Setting | What it does |
|---|---|
| Decimals | Decimal places shown for a wired number. |
| Label | Text in front of the value, such as "Speed: ". |
| Text colour |  |
| Align left |  |
| Number format | As is, rounded down, short with a unit (1.5k) or seconds as a duration (1:02:03). |
| Heading | A bar over the value with this text; none when empty. |
| Second heading |  |
| Two values | Value2 under Value, each in half of the screen. |

<br clear="right">

## Text Screen

<img src="../../images/tools/text_screen.jpg" alt="The Text Screen tool's page" width="300" align="right">

Shows Text in lines; <br> or a newline starts the next one. While Text is empty, the text set in its tool. Color and Background are RGB 0-1; unconnected uses the screen's own.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Text` | String | What is shown, up to 1024 characters; <br> or a newline starts a new line. |
| `Color` | Vector | Colour of the letters as RGB 0-1; unconnected uses the one set in its tool. |
| `Background` | Vector | Colour of the ground as RGB 0-1; unconnected uses the one set in its tool. |

**Settings**

| Setting | What it does |
|---|---|
| Across | Where the lines stand: left, centred or right. |
| Down | Where the text stands: at the top, in the middle or at the bottom. |
| Background |  |
| Font |  |
| Text | Shown while nothing comes in at Text; <br> starts a new line. |
| Text colour |  |
| Text size | At 1 fifteen lines fit the screen, at 15 a single one. |

<br clear="right">

## Screen

<img src="../../images/tools/screen.jpg" alt="The Screen tool's page" width="300" align="right">

Shows a layout of texts, boxes, bars, circles and lines. Every property of a shape can follow a wire input. Pressing use on it is a touch: TouchX and TouchY say where, in the layout's units, Touched pulses, Touching stays on while held, Toucher names who.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `TouchX` | Number | Where the screen was touched last, in the layout's units from its left edge. |
| `TouchY` | Number | Where the screen was touched last, in the layout's units from its top edge. |
| `Touching` | Bool | True while somebody holds use on it. |
| `Touched` | Trigger | Pulses with every touch: somebody looks at it and presses use. |
| `Toucher` | Entity | Who touched it last, as an entity. |

<br clear="right">

## Oscilloscope

<img src="../../images/tools/oscilloscope.jpg" alt="The Oscilloscope tool's page" width="300" align="right">

Draws a glowing trace of the point X, Y (-1 to 1 each, 0 in the middle) over the last seconds, like Wiremod's oscilloscope. While Pause is true the trace stands still.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `X` | Number | Horizontal position of the point, -1 (left) to 1 (right). |
| `Y` | Number | Vertical position of the point, -1 (bottom) to 1 (top). |
| `Pause` | Bool | Freezes the trace while true. |

**Settings**

| Setting | What it does |
|---|---|
| Trace colour |  |
| Seconds shown | How much time the trace shows before a point has faded. |

<br clear="right">

## Chip Screen

<img src="../../images/tools/pixel_screen.jpg" alt="The Chip Screen tool's page" width="300" align="right">

Shows the pictures a chip draws with its Render library. Wire Link into a Screen input of the chip, or place the screen on the chip or the chip on the screen: the chip shows a picture with screen:Show( Render.Frame() ) and hears a touch with screen.Touched. 512 by 384 units, shapes, lines and text; only what changed in a picture crosses the network. Pressing use on it is a touch.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Link` | Screen | The Chip Screen itself: into a Screen input of a chip, which then shows pictures on it and hears its touch. |

**Settings**

| Setting | What it does |
|---|---|
| Also on the HUD | The picture is also on your screen and on that of whoever sits in a seat of the same contraption, without a background of its own. |
| HUD position | Which corner of the screen the picture sits in. |
| HUD size | How large the picture is on the HUD, as a share of its 512 by 384 units. |

<br clear="right">
