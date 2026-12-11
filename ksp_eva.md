# ksp_eva

*EVA* · area: Autopilots. Made from the tool code of release `r3` (commit `b7a552a`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Kerbals outside the ship. action: status - who is aboard or outside, what the kerbal is doing, jetpack propellant, hatches and ladders in reach, nearby vessels. Also each kerbal's trait and level and the repair kits carried (aboard: per kerbal, and kits stored in the ship's parts); outside: repair_skill, repair_kits, inventory, and broken parts within 50 m. start - send a kerbal out of the vessel being flown (kerbal: a name; default the first aboard). The kerbal becomes the vessel you control, usually holding the ladder by the hatch. let_go - release the ladder. get_up - stand a fallen kerbal up. jump. jetpack (on: true/false). walk - on the ground, walk or run to lat/lon, a vessel (target), or heading + distance_m. fly - by jetpack to a vessel's hatch or a named part (target, part), in space or in low gravity. part takes the id from ksp_eva parts or ksp_vessel_parts, or a title; one that matches nothing is refused. To a part with no hatch the kerbal stops within reach of its EVA buttons and HOLDS there (up to 10 min, or until the next movement, stop or repair); wait with ksp_wait until={"program_done": true} only for hatches, and check status's program "holding ..." for parts. parts - the EVA-only buttons (Repair and others) on parts of other craft within 50 m (target: one craft; radius_m), each with the part's id and state, the distance and the button's range, and ready or what is missing (too far, needs an engineer, needs N repair kits). repair - press the game's own Repair on ONE broken part (part: its id; target: the craft). Refused with the reason, nothing used up, when not ready (see parts) or when another player flies that craft. Uses up the game's number of repair kits; a repaired panel is left retracted. board - go back to a ship (target, default the nearest with a free seat) and climb in: by jetpack where it can lift a kerbal, otherwise on foot and up a ladder (the ship needs rungs from the ground to the hatch; ksp_part_info gives a pod's hatch angle for placing them). flag - plant a flag (name: the site name). stop - cancel the movement. Walk, fly and board return at once; ksp_wait until={"program_done": true}. EVA reports and surface samples: ksp_science run while the kerbal is the vessel being flown. Switch back to the ship with ksp_vessels switch.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `status`, `start`, `walk`, `fly`, `board`, `parts`, `repair`, `let_go`, `get_up`, `jump`, `jetpack`, `flag`, `stop` |  |
| `kerbal` | text |  |
| `target` | text |  |
| `part` | text |  |
| `lat` | number |  |
| `lon` | number |  |
| `heading` | number |  |
| `distance_m` | number |  |
| `radius_m` | number |  |
| `run` | true/false |  |
| `on` | true/false |  |
| `name` | text |  |
| `speed` | number |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
