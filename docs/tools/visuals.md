# Visuals

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Lamp

<img src="../../images/tools/lamp.jpg" alt="The Lamp tool's page" width="300" align="right">

Lights up while On. Color is RGB 0-1; unconnected uses the lamp's own color.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | Lights the lamp while true. |
| `Brightness` | Number | How bright it shines, 0 to 50; 1 is normal and the value when unconnected. |
| `Color` | Vector | Light color as RGB 0-1; unconnected uses the color set in its tool. |

**Settings**

| Setting | What it does |
|---|---|
| Animated | Plays a pattern over the light: flicker, candle, strobe, pulse. |
| Offset | Lamps with the same pattern flicker in step; an offset puts this one out of it. |
| Speed | How fast the pattern plays; 0 holds it still. |
| Falloff | How quickly the light fades on its way out: 0 stays strong to the edge of its reach. |
| Brightness | How bright it is until a wire into Brightness says otherwise. |
| Colour | Used while nothing is wired into Color. |
| Beam width | How wide the projector's beam opens, in degrees. The other lamps shine all round. |
| On at start | Lit from the moment it is placed; a wire into On takes over. |
| Pattern | Which pattern the lamp plays while Animated is on. |
| Reach | How far the light reaches. |
| Casts shadows | Off: the lamp lights through everything and costs far less to draw. |
| Temperature | In Kelvin: low is warm, high is cold, 6500 leaves the colour as it is. |

**Models** (5): Ceiling light, Bulb, Flat ceiling light, Projector, Strip light

<br clear="right">

## Indicator

<img src="../../images/tools/indicator.jpg" alt="The Indicator tool's page" width="300" align="right">

A small light that fades between two colors as Value goes from 0 to 1. A wired Color (RGB 0-1) takes the place of the second one. Casts no light.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Value` | Number | Picks the color: the two colors at the tool's two values, a fade in between. |
| `Color` | Vector | Color as RGB 0-1, in place of the tool's second color; unconnected uses the tool's. |

**Settings**

| Setting | What it does |
|---|---|
| Colour at 0 | Shown when Value is at the value for colour 0; in between it fades. |
| Colour at 1 | Shown when Value is at the value for colour 1; in between it fades. |
| Value for colour 0 | The input Value at which it shows colour 0. |
| Value for colour 1 | The input Value at which it shows colour 1. |

**Models** (5): Bar, Beacon, Round, Pilot light, Square

<br clear="right">

## HUD Indicator

<img src="../../images/tools/hud.jpg" alt="The HUD Indicator tool's page" width="300" align="right">

Shows Value, or Text when Text is not empty, on the screen of the player who placed it, and of whoever sits in a seat of the same contraption. Its tool gives the value a unit, decimals, a colour and a bar.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Value` | Number | Number shown, to two decimals, while Text is empty. |
| `Text` | String | Shown instead of Value when not empty. |
| `Show` | Bool | Hides it from your screen while false; unconnected is true. |

**Settings**

| Setting | What it does |
|---|---|
| Label | The name shown in front of the value on your screen, such as "Speed". |
| Unit | What follows the value, such as “km/h”. |
| Decimals |  |
| Colour | The colour of the value and of the bar. |
| Show a bar | A bar beside the value: empty at “Bar from”, full at “Bar to”. |
| Bar from |  |
| Bar to |  |

<br clear="right">

## Colorer

<img src="../../images/tools/colorer.jpg" alt="The Colorer tool's page" width="300" align="right">

Tints a prop. Color is RGB 0-1, Alpha 0-1. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to, and gives it its own colour back when it leaves. Set to paint along a beam, it paints the prop of yours its beam ends on at every Fire pulse instead, and that colour stays.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Color` | Vector | Tint as RGB 0-1; unwired, it tints with its tool's colour. |
| `Alpha` | Number | Opacity, 0 (invisible) to 1 (solid); unconnected is 1. |
| `Entity` | Entity | What it acts on: an entity from a Target Finder, an Entity Probe or an Entity gate. Only props of yours, never players. Wired but empty: it acts on nothing. |
| `Fire` | Trigger | A pulse paints what the beam ends on, in the colour it has right now. Only when it is set to paint along a beam. |

**Settings**

| Setting | What it does |
|---|---|
| Colour | What it tints with until a wire into Color takes over. Its opacity counts too. |
| Paint along a beam | Paints the prop of yours its beam ends on at every Fire pulse, and that stays. Off, it tints the prop it sits on for as long as it is there. |
| Range | How far the beam reaches; the server caps it like a ranger's. |
| Show beam | Draws the beam to what it hits, for everyone; it flashes when the colorer paints. |

<br clear="right">

## Materializer

<img src="../../images/tools/materializer.jpg" alt="The Materializer tool's page" width="300" align="right">

Gives a prop the material picked in its tool, or the one named in Material, a .vmat path such as materials/dev/black_grid_8.vmat; empty gives it its own back. Acts on the entity wired to Entity; with nothing wired, on the prop it sits on, or the one its tool's right click linked it to. Set to paint along a beam, it gives the material to the prop of yours its beam ends on at every Paint pulse instead, and it stays.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Material` | String | A .vmat path such as materials/dev/black_grid_8.vmat; empty gives the prop its own back. Unwired, the material picked in its tool counts. |
| `Entity` | Entity | What it acts on: an entity from a Target Finder, an Entity Probe or an Entity gate. Only props of yours, never players. Wired but empty: it acts on nothing. |
| `Paint` | Trigger | A pulse gives what the beam ends on the material. Only when it is set to paint along a beam. |

**Settings**

| Setting | What it does |
|---|---|
| Paint along a beam | Gives its material to the prop of yours its beam ends on at every Paint pulse, and that stays. Off, the prop it sits on wears the material for as long as the part is there. |
| Range | How far the beam reaches; the server caps it like a ranger's. |
| Show beam | Draws the beam to what it hits, for everyone; it flashes when the materializer paints. |

<br clear="right">

## Cam Controller

<img src="../../images/tools/camera.jpg" alt="The Cam Controller tool's page" width="300" align="right">

While On, moves the view of whoever sits in a seat of the same contraption to Position, looking along Direction, like Wiremod's Cam Controller; with no seat on it, its owner's view. Unwired, it looks out of its own face. FOV above 0 sets the field of view.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | Shows the view while true. |
| `Position` | Vector | World position of the camera; unwired, its own. |
| `Direction` | Vector | Direction it looks; unwired, the way its face points. |
| `FOV` | Number | Field of view in degrees, 10 to 150; 0 leaves it as it is. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Viewing` | Bool | True while someone looks through it. |
| `HitPos` | Vector | Where the camera's view lands. |

<br clear="right">

## Trail

<img src="../../images/tools/trail.jpg" alt="The Trail tool's page" width="300" align="right">

Draws a trail behind itself wherever it moves. Unwired it is on, in the colour, length and width it was placed with; On switches it, Color is RGB 0-1, Length is seconds, Width is in units.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | Switches the trail; unconnected it is on. |
| `Color` | Vector | Colour as RGB 0-1; unconnected, the one it was placed with. |
| `Length` | Number | How long the trail stays, 0.1 to 10 seconds. |
| `Width` | Number | Width at the part, 0.1 to 64 units; it tapers to nothing. |

**Settings**

| Setting | What it does |
|---|---|
| Colour | The trail's colour; a wire into Color takes over. |
| Length | How long the trail stays behind, in seconds. |
| Width | How wide the trail is where it leaves the part. |
| End width | How wide the trail is where it ends; 0 tapers to nothing. |
| Opacity | How solid the trail is; it always fades out towards its end. |

<br clear="right">

## Decal Painter

<img src="../../images/tools/painter.jpg" alt="The Decal Painter tool's page" width="300" align="right">

Paints its decal where its beam ends on every Paint pulse, at most ten a second: on the map or on a prop of yours, never on a player. It keeps its newest decals and takes the oldest away; Clear takes all of them. Count is how many there are.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Paint` | Trigger | A pulse paints one decal where the beam ends. |
| `Clear` | Trigger | A pulse takes all of its decals away. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Count` | Number | How many of its decals there are right now. |

**Settings**

| Setting | What it does |
|---|---|
| Keep | How many of its decals stay; one more takes the oldest away. |
| Random turn | Turns each decal by chance, so a row of them does not look stamped. |
| Range | How far it reaches; the server caps it like a ranger's beam. |
| Scale |  |
| Show beam | Draws the beam to what it hits, for everyone; it flashes when the painter paints. |
| Sound | Its spray when it paints. |
| Tint |  |

<br clear="right">
