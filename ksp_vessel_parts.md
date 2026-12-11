# ksp_vessel_parts

*Vessel parts* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Parts of the vessel in flight (or of the craft open in the editor) with their state: engine running or flamed out, parachute stowed or deployed, panels extended, fuel in each tank, and the id used by ksp_part_action.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `search` | text |  |
| `kind` | text | engine, tank, decoupler, parachute, solar_panel, antenna, experiment, docking_port, landing_leg, wheel, rcs, light, command, fairing... |

## Where this wiki uses it

* [Refueling](Refueling)
* [Tools and autopilots](Tools-and-autopilots)
