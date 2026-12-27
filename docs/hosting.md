# Hosting

This page is for whoever runs the server: what you can limit, what you can switch off and what the admin window does.
For every control it says what happens to contraptions that are already running.

## The settings window

FluxWire has one settings window, titled **FluxWire settings**. Open it in either of two ways:

- Open Sandbox's context menu (`C` unless you bound another key). On the bar along its top, open **FluxWire** and click **Settings…**.
- Open the FluxWire tab in the spawn menu with no FluxWire tool picked and click **Open the settings**.

<!-- picture to come: ![The FluxWire settings window on the host, with the Server section open on the Chips page](../images/settings-window.jpg) -->

The rail on the left has a **Search settings…** box and two sections:

| Section | Who sees it | What it holds |
|---|---|---|
| **Yours** | Every player | What a player decides for their own screen: the card of a part, the Debugger, outlines, previews, sound volume, how far wires and chip screens are drawn. Saved on that player's machine. |
| **Server** | Only the host | Limits, rights and protection for everyone on the server. |

Admins do not get the **Server** section. They work in the admin window.

Both sections start with **Profiles**: whole sets of settings under a name. Type a name and click **Save as** to make one, click a profile to switch to it. Changes are saved to the active profile as you make them, and they apply at once.

## Limits

### Limits by player count

The server's **Profiles** page offers **Limits by player count**: one preset each for 1, 5, 10, 20, 30 and 50 players. The size that fits your lobby is marked. Point at a preset to read its numbers.

A preset makes a new profile and switches to it. It sets the parts, wires and evaluations per player, the evaluations for the whole server, the three chip step budgets and the chips per player. It changes nothing else.

### Limits per player

| Setting | Starts at | What it does |
|---|---|---|
| **Parts in total** | 110 | How many FluxWire parts one player may have. A part over the limit is not placed. |
| **Wires** | 220 | How many wires one player may have at once. A wire over the limit is refused. |
| **Evaluations per tick** | 260 | How often one player's gates may run per tick. The rest waits for the next tick, so a circuit over it runs slower. |

### Limits for the whole server

| Setting | Starts at | What it does |
|---|---|---|
| **Evaluations per tick** | 1300 | How often all gates on the server may run per tick together. |
| **Longest text on a wire** | 4096 | Longer texts are cut off at this many characters. |

### Limits per kind of part

This page has one number field per kind of part: how many of it a player may have. All plain gates share one field, **Gates (all kinds together)**.

- An empty field means only the total applies.
- `0` switches the part off. A player who tries to place it reads "{part}: switched off on this server".
- The Chip starts at 29 per player. Every other field starts empty.

### Devices, turrets and explosives

**Devices** caps what parts may do: sensor and screen updates per second, the strongest thruster and forcer, the longest beam, the widest target finder. A tool setting above a cap is cut down to it, and the player is told.

Three switches there act on parts that already stand:

| Switch | Off means |
|---|---|
| **Allow sounds (emitters and chips)** | Sound emitters and the chips' sound library are silent. |
| **Allow teleporters** | A teleporter stays where it is whatever its wires say. |
| **Allow prop spawners** | A prop spawner spawns nothing whatever its wires say. |

**Turrets and explosives** holds **Who may place turrets, explosives and igniters**, the caps for their damage, and **Turrets hurt players**. Their damage counts as their owner's, so Sandbox's own PvP setting still applies.

### General

| Setting | Starts at | What it does |
|---|---|---|
| **Only owners may edit** | on | Players may only wire and change their own parts and props. Admins always may. |
| **Tool range** | 4096 | How far from a player FluxWire's tools reach. |
| **Everyone sees everyone's usage** | on | Off: only the host and admins see other players' numbers in the Usage window. |

The Usage window (**FluxWire**, **Usage…** in the context menu) shows every player's parts, wires, circuit load and chips against these limits.

## Chips

Chips run their scripts on the host. Other players see a chip's name and ports, not its text.

### Who may place chips

**Who may place chips** starts at **Admins**. Set it to **Everyone** to open chips to all players. It decides who may place chips and give them scripts. Chips already placed keep running.

A player who may not reads "This server does not let you place chips".

### Budgets

| Setting | Starts at | What happens over it |
|---|---|---|
| **Steps per chip and tick** | 240 | What one chip may compute on average: a statement is one step, a call four. Over it the chip stops. A single tick may reach ten times it. |
| **Steps per player and tick, all chips** | 240 | All of one player's chips together, on average. Over it their heaviest chip stops. |
| **Steps per tick, all chips on the server** | 1200 | All chips together. Over it the heaviest chip of the player who uses most stops. |
| **Memory per chip (kB)** | 1024 | Memory one chip's script may use on the host. |
| **Longest script (kB)** | 32 | A longer script does not load. |

A chip that stops says why, on its card and to its owner. It starts again when its owner uploads the script again.

### Host time, and "not started"

On top of the step budgets, each player's chips together may take a tenth of the host's time. Loading a script counts, and so does running it. There is no setting for this.

When a player has used their share up:

- An upload is refused with "Your chips have cost the server a lot of time — load again in {seconds} s."
- A chip that would start anyway, for example one pasted with the Duplicator, shows "not started: its owner's chips have used too much of the host's time; load the script again in a moment".

A chip that reads "not started" has not run its script. Its owner uploads the script again a moment later and it starts.

### Libraries and their rights

Every chip library has its own switch. Each takes **Nobody**, **Admins** or **Everyone**.

| Setting | Starts at | Covers |
|---|---|---|
| **Whose chips may use Entities** | Everyone | Finding and tracing objects, and the events for objects that appear and die. |
| **Whose chips may use Players** | Everyone | The list of players and the events for joining, leaving, spawning, dying and being hurt. |
| **Whose chips may use Chat** | Everyone | Hearing every chat line. Writing goes to the chip's owner alone. |
| **Whose chips may use Server** | Everyone | The server's name, map and player count, read only. |
| **Whose chips may use Input** | Everyone | The keys of the chip's owner, nobody else's. |
| **Whose chips may move their own objects** | Everyone | Moving, turning, freezing, colouring and removing. Always only the owner's objects. |
| **Whose chips may play sounds** | Everyone | Sounds from chips. The switch for sounds under **Devices** silences them too. |
| **Whose chips may spawn props** | Admins | Props made by chips. Sandbox's own prop limit applies on top. |
| **Whose chips may create holograms** | Admins | Holograms made by chips. |
| **Whose chips may create particle emitters** | Admins | Particle emitters made by chips. |
| **Whose chips may move and heal players** | Admins | Teleporting, setting health, giving velocity, to any player. |
| **Whose chips may create entities and weapons** | Admins | Chairs, NPCs, vehicles and weapons. Sandbox's limits apply on top. |

When a chip calls a library its owner may not use, the call answers `nil` and `Failure.NotAllowed`, and the library's events stay silent. The chip's console tells its owner which library is switched off.

**What chips may find and read** sets how far a chip sees: **Nothing but itself**, **Its owner's objects** (the start value) or **Every object**. Players are always there as players.

Each thing chips make has a count per player, all of one player's chips together: props 50, holograms 200, particle emitters 16, looping sounds 8, entities 10.

### Reading scripts

**Host and admins may read every script** is on at first. Whoever runs a server must be able to see what runs on it. The owner is told each time, and reading a script on the admin window's **Scripts** page is written to the log. Switch it off and nobody but a chip's owner reads its text.

## Protection

The **Protection** page of the server settings holds the brakes that work without staff.

| Setting | Starts at | What it does |
|---|---|---|
| **Parts placed per second** | 8 | Faster placing is ignored. The player reads "Too fast — FluxWire ignored some of your actions." |
| **Wire actions per second** | 15 | The same for wiring. |
| **When a circuit stays over budget** | Pause circuits | **Slow down**: it simply runs slower. **Pause circuits**: it stops for a while and its owner is told. |
| **Over budget for (seconds)** | 5 | How long a player's circuits may stay over their evaluations before they are paused. |
| **Pause for (seconds)** | 10 | How long they stay paused. |

A paused player's parts stand still and say so on their cards ("Paused: over budget"). After the pause the circuits run again by themselves and the player reads "Your FluxWire circuits are running again."

## The admin window

Open it from the context menu: the **FluxWire Admin** tile on the left, or **FluxWire**, **Admin…** on the bar.

<!-- picture to come: ![The FluxWire Admin window on the Players page with one player picked and their drawer open](../images/admin-window.jpg) -->

The window is for staff: the host, players with Sandbox's admin permission, and players with the trust level **Moderator**. Anyone else reads "For staff only".

Its pages are **Status**, **Players**, **Log**, **Bans**, **Trust levels**, **Protection** and **Scripts**. At the foot of the rail sits the server's breaker.

### The breaker

| Control | What it does to running contraptions |
|---|---|
| **Lockdown** | What exists keeps running. Placing, wiring and uploading is refused for everyone whose trust level does not allow it. Players read "FluxWire lockdown: only trusted players may build." |
| **Stop everything** | Asks first. Then everything FluxWire stands still on the whole server: no circuit runs and every chip is stopped. Everyone reads "FluxWire emergency stop: every circuit and chip stands still." |
| **Let everything run** | Ends the emergency stop. Circuits run again. Chips do not: their owners upload their scripts again. |

Any member of staff can use the breaker.

> [!WARNING]
> An emergency stop ends every running chip. Releasing it does not bring them back. Each owner has to upload their script again.

A lockdown is kept across a server restart. An emergency stop is not.

### Players

The list shows every player the host knows, with their parts, wires, chips and load. Click a player to open their page.

| Control | What it does |
|---|---|
| **Trust level** | Sets the player to **Restricted**, **Standard**, **Trusted** or **Moderator**. |
| **Pause their circuits** | Everything they built stands still and their chips stop, until you let it run. The player reads "Staff paused your FluxWire circuits." |
| **Let their circuits run** | Their circuits run again. Stopped chips are restarted by their owner. |
| **Remove all their parts** | Asks first. Their parts and wires are deleted from the world. There is no undo. |
| **Ban from FluxWire…** | Opens the ban window. |
| **Their log**, **Their scripts** | Open the log or the scripts page for this player. |

Nobody can pause, ban or limit the host. Only admins act on admins and moderators.

### Banning a player

A ban is from FluxWire, not from the server. The player keeps playing but cannot place, wire or upload FluxWire parts while the ban lasts. It is written to the log.

| Field | Choices |
|---|---|
| **How long** | 15 minutes, 1 hour, 1 day, 1 week, or until lifted. |
| **Reason** | Free text. |
| **Stop their circuits and chips** | What they built stands still while the ban lasts. |
| **Remove all their parts** | Deletes everything they built, now. There is no undo. |

Without either option, what the player built keeps running. The **Bans** page lists the bans. **Lift ban** ends one.

### Trust levels

Every player starts at **Standard**.

| Level | What it means at first |
|---|---|
| **Restricted** | Half the limits. No weapons, chips or chip props. |
| **Standard** | Everything as the server settings say. |
| **Trusted** | Twice the limits, weapons and chips, builds in a lockdown. |
| **Moderator** | Like Trusted, and opens the admin window. |

The **Trust levels** page is a table of levels and areas: **Limits**, **Weapons**, **Chips**, **Chips: read**, **Chips: move**, **Chips: spawn**, **Chips: players** and **Builds in a lockdown**. Click a cell to change it. **Limits** is a factor on the server's limits, from a quarter to four times. **Builds in a lockdown** is yes or no. Every other cell follows the server setting, always allows or never allows.

Only admins change this table, and only admins make a player a Moderator. Admins stand above all levels.

### Abuse protection

The **Protection** page of the admin window holds rules of one form: if something happens a number of times within a number of seconds, the host acts. Admins are never counted.

| Counted | Start rule |
|---|---|
| **Too fast** | 30 times in 10 seconds: **Tell staff** |
| **Limit reached** | 20 times in 30 seconds: **Tell staff** |
| **Refused** | 20 times in 30 seconds: **Tell staff** |
| **Chip stopped** | 5 times in 60 seconds: **Pause circuits** |
| **Overload** | 3 times in 300 seconds: **Ban** for 10 minutes |

The three actions are **Tell staff**, **Pause circuits** and **Ban**. Only admins add, change and save rules.

### Scripts

The **Scripts** page keeps every script a player uploaded, and what changed between versions. The host keeps the last 40 versions per player.

Only admins read the text, and only while **Host and admins may read every script** is on. The owner is told.

### Log

The log records building, wiring, chips, refusals, protection and what staff did. It updates as things happen. You can search it and look at earlier days. **Keep the log for**, on the admin window's **Protection** page, sets how many days it is kept: 3, 7, 14, 30 or 90, and 14 at first. Only admins change that.

Bans, trust levels, protection rules, the log and the scripts are kept on the host across restarts.
