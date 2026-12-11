# ksp_plan

*Plan maneuver* · area: Autopilots. Made from the tool code of release `r3` (commit `b7a552a`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Create a maneuver node for a standard maneuver and report where it leads. circularize (at apoapsis or periapsis); set_apoapsis / set_periapsis (altitude_km, burning at the opposite apsis); transfer (to the current target: a moon of the body you orbit such as the Mun, another vessel in the same orbit system, or another planet when you are in a parking orbit; waits for the right departure time and tunes the burn for an encounter with periapsis_km at the target); rendezvous (with a target craft on nearly the same orbit, a few km away: a phasing burn so that it is met after one to eight orbits; the result's meet_in_s says when: plan match_velocity with in_seconds then; transfer would wait days for the phase to come round); correct (a small mid-course burn that restores periapsis_km at the target body, or at 'body' such as Kerbin on the way home; use it after any long transfer burn); return (from a moon's orbit back to its planet with periapsis_km there, default a reentry altitude); match_planes (with the target, at the next crossing); match_velocity (with the target at closest approach). Replaces existing nodes. Then fly it with ksp_execute_node.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `maneuver` (required) | one of: `circularize`, `set_apoapsis`, `set_periapsis`, `transfer`, `rendezvous`, `correct`, `return`, `match_planes`, `match_velocity` |  |
| `at` | text | apoapsis or periapsis (circularize, set_*), or 'highest' for match_planes. |
| `altitude_km` | number |  |
| `periapsis_km` | number |  |
| `in_seconds` | number |  |
| `body` | text | For correct: the body to arrive at, if it is not the target. |

## Where this wiki uses it

* [Playing a career](Playing-a-career)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
