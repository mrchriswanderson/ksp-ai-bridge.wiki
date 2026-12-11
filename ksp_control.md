# ksp_control

*Flight controls* · area: Flying. Made from the tool code of release `r3` (commit `045909b`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Direct controls for the active vessel. Any combination of: throttle (0 to 1, held until changed), stage=true (fire the next stage), sas / rcs / gear / lights / brakes (true or false), sas_mode (stock SAS: StabilityAssist, Prograde, Retrograde, Normal, Antinormal, RadialIn, RadialOut, Target, AntiTarget, Maneuver), abort=true, action_group (1 to 10), and raw stick input pitch / yaw / roll and RCS translation x / y / z or wheel_steer / wheel_throttle (each -1 to 1) held for 'seconds'. Prefer ksp_attitude for pointing and the autopilot tools for whole maneuvers.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `throttle` | number |  |
| `stage` | true/false |  |
| `sas` | true/false |  |
| `sas_mode` | text |  |
| `rcs` | true/false |  |
| `gear` | true/false |  |
| `lights` | true/false |  |
| `brakes` | true/false |  |
| `abort` | true/false |  |
| `action_group` | number |  |
| `pitch` | number |  |
| `yaw` | number |  |
| `roll` | number |  |
| `x` | number |  |
| `y` | number |  |
| `z` | number |  |
| `wheel_steer` | number |  |
| `wheel_throttle` | number |  |
| `seconds` | number |  |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
