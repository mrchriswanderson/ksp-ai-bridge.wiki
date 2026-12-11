# ksp_resources

> **New in this fork:** upstream has no such tool.

*Resources and refueling* · area: Refueling. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The flown craft's resources, and moving them between its tanks: refueling. Resources move only within one craft, so a tanker docks first (docked, or held by a Klaw, two craft are one). action=list (default): each resource's total, room and whether it can be moved; the same by the craft each part came from before a dock ("crafts": a visitor and the station told apart); with resource, each tank (its id, part, craft, amount). action=transfer moves resource (one, or a list such as ["LiquidFuel", "Oxidizer"], each on its own) from the parts in from or the craft from_craft to those in to or to_craft (part ids, names or titles, as list or ksp_vessel_parts give them; a craft's name as list gives it), amount units (left out: as much as fits), keeping leave in the givers (units, or a share of their capacity such as "50%": a reserve for the trip home). It runs in the game by itself, as the game's own In/Out buttons do: each receiving tank takes at most a twentieth of its capacity per game second (a full tank in 20 s), the givers in step. The reply says what will move and about how long; a flight event says when it is done and ends a ksp_wait. action=stop ends it early. action=flow switches tanks' flow off (on=false: they neither give nor take, so the engines leave them alone, a reserve) or back on (on=true), for resource (one or a list) in the parts in parts or every part of the craft craft (left out: the whole craft); the reply lists each tank with its flow; locking every charged ElectricCharge tank (no power left for probe cores and SAS) is refused unless force=true. The game's rules apply: solid fuel and ablator never move; with the save's "obeys crossfeed rules" on, only between parts that can crossfeed; in a career the R&D building upgraded once; a tank whose flow is switched off in its window neither gives nor takes. A time warp on rails or switching craft stops a transfer. Under LunaMultiplayer: only the craft you fly (refused while spectating); the other players at your time see the new amounts within a few seconds, so stay docked about 6 s after the transfer ends; a player behind you in time sees them only once their clock gets there.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` | one of: `list`, `transfer`, `stop`, `flow` |  |
| `resource` | list | list: one resource's tanks; transfer: the resource or resources to move (LiquidFuel, Oxidizer, MonoPropellant, XenonGas, ElectricCharge, Ore ...). |
| `from` | list | transfer: the giving parts (ids, names or titles). |
| `to` | list | transfer: the receiving parts (ids, names or titles). |
| `from_craft` | text | transfer: every part of the craft (as list names it, under crafts) that gives. |
| `to_craft` | text | transfer: every part of the craft (as list names it, under crafts) that receives. |
| `amount` | number | transfer: units of each resource to move (default: as much as fits). |
| `leave` | text | transfer: kept in the givers: units ("200") or a share of their capacity ("50%"). |
| `parts` | list | flow: the tanks' parts (ids, names or titles). |
| `craft` | text | flow: every part of the craft (as list names it, under crafts). |
| `on` | true/false | flow: true lets the tanks flow, false switches their flow off. |
| `force` | true/false | flow: lock even the last charged ElectricCharge tank. |

## Where this wiki uses it

* [Home](Home)
* [Multiplayer](Multiplayer)
* [Refueling](Refueling)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
