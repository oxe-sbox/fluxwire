# Input & Output

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[All tools](README.md)

## Button

<img src="../../images/tools/button.jpg" alt="The Button tool's page" width="300" align="right">

On while held (or toggled on); Pressed pulses on every press. Count is the number of presses, User who pressed last. Value is its on or off value, set in its tool.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `On` | Bool | True while held or toggled on; Inverted in its tool flips that. |
| `Pressed` | Trigger | Pulses on every press. |
| `Count` | Number | How many times it has been pressed. |
| `User` | Entity | The player who pressed it last, as an entity. |
| `Value` | Number | The on value set in its tool while On is true, its off value otherwise. |

**Settings**

| Setting | What it does |
|---|---|
| Colour when off | The cap's colour while the button is off. The panel, dome and small button show it. |
| Colour when on | The cap's colour while the button is on. The panel, dome and small button show it. |
| Inverted | The On output is true while the button is not pressed. |
| Value when off | What the Value output reads while the button is off. |
| Value when on | What the Value output reads while the button is on. |
| Show last user and count | Shows who pressed last and how often, on a small display in front of the button. |
| Toggle mode | Off: on while held. On: every press flips it. |
| Only I may use it | Only you may press it, not another player's FluxWire User either. |
| Sound | Its click when pressed. |

**Models** (5): Dome button, Panel button, Small button, Big button, Round button

<br clear="right">

## Key Input

<img src="../../images/tools/key.jpg" alt="The Key Input tool's page" width="300" align="right">

Follows a keyboard key of the player who placed it. Value is 1 while the key is held and -1 while its second key is; in ramp mode holding a key moves Value between its limits, and Reset puts it back to its start.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Reset` | Trigger | Puts a ramp back to its start value. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Down` | Bool | True while the key is held; in toggle mode, every press flips it. |
| `Pressed` | Trigger | Pulses every time the key goes down. |
| `Value` | Number | 1 while the key is held, -1 for the second key, else 0. In ramp mode the value between its two limits. |

**Settings**

| Setting | What it does |
|---|---|
| Highest value |  |
| Lowest value |  |
| Ramp the value while held | On: holding the key moves Value up and the second key moves it down, between the lowest and the highest value. Off: Value is 1, -1 or 0. |
| Change a second | How much the value changes in a second while a key is held. |
| Starts at |  |
| Toggle mode | Off: on while the key is held. On: every press flips it. |

<br clear="right">

## Keyboard

<img src="../../images/tools/keyboard.jpg" alt="The Keyboard tool's page" width="300" align="right">

Use it and your keys go to the wires instead of the game, until you press Esc. Key is the key pressed last, Held the keys held now, Text the line typed so far.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Kick` | Trigger | A pulse ends the use. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `InUse` | Bool | On while somebody types on it. |
| `User` | Entity | The player who types or typed last, as an entity. |
| `Key` | String | The name of the key pressed last: a letter, a digit, space, enter, kp_1 ... |
| `Pressed` | Trigger | Pulses for each key that goes down. |
| `Held` | Array | The names of the keys held now, in the order they went down. |
| `Text` | String | The line typed so far. Backspace takes a character off. |
| `Entered` | Trigger | Pulses on Enter. The next key starts a new line. |

**Settings**

| Setting | What it does |
|---|---|
| Only I may use it | Only you may type on it. |

<br clear="right">

## Text Input

<img src="../../images/tools/text_input.jpg" alt="The Text Input tool's page" width="300" align="right">

Use it to type a text. Submitted pulses when a text is entered, User is who entered it.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Text` | String | The last text typed into it. |
| `Submitted` | Trigger | Pulses each time a text is entered. |
| `User` | Entity | The player who entered the last text, as an entity. |

**Settings**

| Setting | What it does |
|---|---|
| Only I may use it | Only you may type into it. |
| Show the text | A display behind the keys shows what was typed. Off: the keyboard alone. |

<br clear="right">

## Dial

<img src="../../images/tools/dial.jpg" alt="The Dial tool's page" width="300" align="right">

A number you step up by using it, and down by using it while holding run. Reset sets it back to where it started, a wired Set moves it to that number whenever it changes. User is who turned it last.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Reset` | Trigger | A pulse sets it back to the value it started at. |
| `Set` | Number | Moves it to this number whenever the number changes; it can still be turned by hand afterwards. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Value` | Number | Its number, between the lowest and highest value set in its tool. |
| `Changed` | Trigger | Pulses whenever the number changes. |
| `User` | Entity | The player who turned it last, as an entity. |

**Settings**

| Setting | What it does |
|---|---|
| Highest value |  |
| Lowest value |  |
| Only I may use it | Only you may turn it. |
| Starts at | Its value when placed; Reset goes back to it. |
| Step | How much one use changes the value. |
| Sound | Its click when turned. |

<br clear="right">

## Radio

<img src="../../images/tools/radio.jpg" alt="The Radio tool's page" width="300" align="right">

Sends SendA-SendD to every radio on the same channel, without wires. A-D carry what the others send. A wired Channel replaces the one it was placed with.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `SendA` | Number | Comes out of A on the other radios on the channel; sent only while wired. |
| `SendB` | Number | Comes out of B on the other radios on the channel; sent only while wired. |
| `SendC` | Number | Comes out of C on the other radios on the channel; sent only while wired. |
| `SendD` | Number | Comes out of D on the other radios on the channel; sent only while wired. |
| `Channel` | Number | Which channel it is on, 0 to 999; unconnected uses the one set in its tool. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `A` | Number | What another radio on the channel sends on SendA. |
| `B` | Number | What another radio on the channel sends on SendB. |
| `C` | Number | What another radio on the channel sends on SendC. |
| `D` | Number | What another radio on the channel sends on SendD. |

**Settings**

| Setting | What it does |
|---|---|
| Channel | Radios on the same channel are connected. |
| Only my radios | On: it only talks to your own radios. Off: to everyone's public radios on the channel. |

<br clear="right">

## Constant

<img src="../../images/tools/constant.jpg" alt="The Constant tool's page" width="300" align="right">

Outputs fixed values. One part can hold several values of different types.

<br clear="right">

## Pod Controller

<img src="../../images/tools/pod.jpg" alt="The Pod Controller tool's page" width="300" align="right">

The keys of whoever sits in a seat of the same contraption (welded or linked to it), like Wiremod's Pod Controller. Driver is who sits, AimPos where they look. Eject throws them out of the seat. Link is the controller itself: one wire into a chip's Link input, which then reads every key through Output. Linked to a seat with its tool's right click, only that seat counts.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Eject` | Trigger | A pulse throws the driver out of the seat. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `W` | Bool | True while the driver moves forward. |
| `A` | Bool | True while the driver moves left. |
| `S` | Bool | True while the driver moves back. |
| `D` | Bool | True while the driver moves right. |
| `Space` | Bool | True while the driver jumps. |
| `Shift` | Bool | True while the driver runs. |
| `Duck` | Bool | True while the driver ducks. |
| `Mouse1` | Bool | True while the driver holds the left mouse button. |
| `Mouse2` | Bool | True while the driver holds the right mouse button. |
| `R` | Bool | True while the driver reloads. |
| `Active` | Bool | True while someone sits in a seat of the contraption. |
| `Driver` | Entity | The driver as an entity; none while nobody sits. |
| `AimPos` | Vector | World position the driver looks at. |

<br clear="right">

## Text Receiver

<img src="../../images/tools/text_receiver.jpg" alt="The Text Receiver tool's page" width="300" align="right">

Hears the chat: Message is the last message a player wrote, Player who wrote it, and Received pulses for each one.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Message` | String | The last chat message it heard, without the start it listens for. |
| `Player` | Entity | The player who wrote it, as an entity. |
| `Received` | Trigger | Pulses for each message it hears. |

**Settings**

| Setting | What it does |
|---|---|
| Only my messages | On: it hears only what you write. |
| Starts with | Only chat messages that start with this are heard, and it is cut off them. Empty: every message. |

<br clear="right">

## Keypad

<img src="../../images/tools/keypad.jpg" alt="The Keypad tool's page" width="300" align="right">

Look at a key and use it to type a code: * takes it back, # enters it. Valid goes on for a while when the code is right, Invalid when it is not; User is who typed it.

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `Valid` | Bool | On for a while after the right code. |
| `Invalid` | Bool | On for a while after a wrong code. |
| `User` | Entity | The player who typed a code last, as an entity. |

**Settings**

| Setting | What it does |
|---|---|
| Code | The digits that open it, up to eight. Only the server keeps it. |
| Seconds denied | How long Invalid stays on after a wrong code, and how long somebody guessing has to wait. |
| Seconds granted | How long Valid stays on after the right code. Until then it takes no further entry. |
| Volume | How loud its keys and answers are; 0 is a silent keypad. |

<br clear="right">

## Eye Pod

<img src="../../images/tools/eye_pod.jpg" alt="The Eye Pod tool's page" width="300" align="right">

The mouse movement of whoever sits in a seat of the same contraption (welded or linked to it), like Wiremod's Eye Pod: aim a turret from the driver's seat. X and Y are the movement since the last reading, SumX and SumY add it up from the moment the driver sat down. Linked to a seat with its tool's right click, only that seat counts.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `Reset` | Trigger | A pulse sets SumX and SumY to 0. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `X` | Number | How far the driver's mouse went to the right since the last reading; to the left is negative. |
| `Y` | Number | How far the driver's mouse went upward since the last reading; downward is negative. |
| `SumX` | Number | The movement to the right added up since the driver sat down or Reset pulsed. |
| `SumY` | Number | The movement upward added up since the driver sat down or Reset pulsed. |
| `Active` | Bool | True while somebody sits in a seat of the contraption. |

**Settings**

| Setting | What it does |
|---|---|
| Sensitivity | What the mouse movement is multiplied by. |
| Invert Y | Pulling the mouse towards you counts up. |
| Limit of the sums | SumX and SumY stay within this much either way; 0 lets them run. |

<br clear="right">

## Plug

<img src="../../images/tools/plug.jpg" alt="The Plug tool's page" width="300" align="right">

The loose end of a connection without a wire between two contraptions, like Wiremod's plug. While a Socket holds it, SendA-SendD come out of the socket's A-D and the socket's SendA-SendD out of its own A-D.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `SendA` | Number | Comes out of A of the socket while it holds the plug. |
| `SendB` | Number | Comes out of B of the socket while it holds the plug. |
| `SendC` | Number | Comes out of C of the socket while it holds the plug. |
| `SendD` | Number | Comes out of D of the socket while it holds the plug. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `A` | Number | What the socket sends on SendA; 0 while none holds the plug. |
| `B` | Number | What the socket sends on SendB; 0 while none holds the plug. |
| `C` | Number | What the socket sends on SendC; 0 while none holds the plug. |
| `D` | Number | What the socket sends on SendD; 0 while none holds the plug. |
| `Connected` | Bool | True while a socket holds the plug. |

<br clear="right">

## Socket

<img src="../../images/tools/socket.jpg" alt="The Socket tool's page" width="300" align="right">

Holds a Plug of yours that comes close enough and carries four numbers each way while it does, like Wiremod's socket: SendA-SendD come out of the plug's A-D, the plug's SendA-SendD out of its own A-D. A Release pulse or a use on the socket lets the plug go.

**Inputs**

| Port | Type | What it is |
|---|---|---|
| `SendA` | Number | Comes out of A of the plug while the socket holds it. |
| `SendB` | Number | Comes out of B of the plug while the socket holds it. |
| `SendC` | Number | Comes out of C of the plug while the socket holds it. |
| `SendD` | Number | Comes out of D of the plug while the socket holds it. |
| `Release` | Trigger | A pulse lets the plug go. It is held again only after it has been away once. |

**Outputs**

| Port | Type | What it is |
|---|---|---|
| `A` | Number | What the plug sends on SendA; 0 while none is plugged in. |
| `B` | Number | What the plug sends on SendB; 0 while none is plugged in. |
| `C` | Number | What the plug sends on SendC; 0 while none is plugged in. |
| `D` | Number | What the plug sends on SendD; 0 while none is plugged in. |
| `Connected` | Bool | True while a plug is plugged in. |

**Settings**

| Setting | What it does |
|---|---|
| Attach range | How close a plug has to come for the socket to hold it, from middle to middle. |
| Sound | Its click when it holds a plug and lets it go. |

<br clear="right">
