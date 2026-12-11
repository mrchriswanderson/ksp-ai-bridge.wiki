# ksp_vessel

*Vessel telemetry* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Telemetry for the vessel being flown: situation, altitude, speeds, attitude, orbit (apoapsis, periapsis, times, inclination, upcoming encounters), thrust, TWR, remaining delta-v per stage, resources, control states, target and next maneuver node. control_level says how much the craft can be steered (full, partial, none), and where the save needs a signal, comms says whether it has one and how strong (a probe out of reach may not be steerable: ksp_comms). full=true adds crew, biome and more.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `full` | true/false |  |

## Where this wiki uses it

* [Limits](Limits)
* [The radio](The-radio)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
