# ksp_node

*Maneuver nodes* · area: Autopilots. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Maneuver nodes by hand. action=list shows each node and the trajectory after it (including encounters and closest approach to the target); add creates one at 'at' (apoapsis, periapsis, now) or in_seconds / ut with prograde, normal and radial delta-v in m/s; edit changes node 'index' (absolute prograde/normal/radial/ut, or add_prograde/add_normal/add_radial/shift_seconds to nudge); remove deletes node 'index', or all nodes if omitted.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `list`, `add`, `edit`, `remove` |  |
| `at` | text |  |
| `in_seconds` | number |  |
| `ut` | number |  |
| `index` | number |  |
| `prograde` | number |  |
| `normal` | number |  |
| `radial` | number |  |
| `add_prograde` | number |  |
| `add_normal` | number |  |
| `add_radial` | number |  |
| `shift_seconds` | number |  |

## Where this wiki uses it

* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
