# ksp_ascent

*Ascent to orbit* · area: Autopilots. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Autopilot: fly from the launch pad (or the surface of any body) to a circular orbit. Handles ignition, the gravity turn, staging, coasting and the circularisation burn. Returns at once; follow it with ksp_wait until={"program_done": true}. Needs roughly 3400 m/s of vacuum delta-v from Kerbin and a lift-off TWR above about 1.2.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `altitude_km` | number | Orbit altitude; default is just above the atmosphere (80 km for Kerbin). |
| `inclination` | number | Orbit inclination in degrees; 0 is equatorial eastward, negative launches southward. |
| `turn_start_speed` | number | Speed in m/s at which to start pitching over (default 60). Raise for low-TWR rockets. |
| `turn_end_altitude_km` | number | Altitude where the pitch reaches horizontal (default about 50 on Kerbin). |
| `turn_shape` | number | 0.3 turns early and aggressively, 0.6 stays steep longer (default 0.45). |
| `max_q_kpa` | number | Throttle back above this dynamic pressure (default 45; 0 disables). |
| `warp` | true/false | Use time warp while coasting (default true). |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [The air](The-air)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
