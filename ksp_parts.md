# ksp_parts

*Parts catalog* · area: Design · reads only, changes nothing. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Search the parts catalog of this install: the game's own parts and those of every mod the player has installed, which are used exactly like the game's own. Returns real numbers (mass, thrust, Isp, fuel capacity, attach nodes) and the exact part 'name' that ksp_build needs. With no arguments it lists the categories, which mods have put parts in, and the looks (themes) parts come in. Never guess part names or statistics; look them up here.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `search` | text | Words to look for in the part name or title, e.g. 'terrier', 'FL-T', 'decoupler 2.5'. |
| `mod` | text | Only parts from this mod (its folder name in GameData), or 'stock', 'Making History', 'Breaking Ground'. |
| `category` | text | Pods, FuelTank, Engine, Control, Structural, Coupling, Payload, Aero, Ground, Thermal, Electrical, Communication, Science, Cargo, Robotics, Utility. |
| `limit` | number | Maximum parts to return (default 40). |
| `include_locked` | true/false | Career/science saves: also show parts that are not researched yet. |

## Where this wiki uses it

* [Describing a craft](Describing-a-craft)
* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
