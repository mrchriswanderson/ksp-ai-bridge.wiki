# ksp_fly

*Fly aircraft* · area: Autopilots. Made from the tool code of release `r3` (commit `b7a552a`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Aircraft autopilot (winged craft in an atmosphere). mode: takeoff - from a runway or flat ground: holds the centreline, rotates, climbs to altitude_m (above sea level, default 1000 m up), retracts the gear, then holds heading and speed. Optional heading to turn to after lift-off, speed, rotate_speed, pitch. cruise - set or change what is held: heading, altitude_m, speed (m/s) or throttle (0 to 1). The hold stays on after every other mode finishes, so the aircraft never flies unattended. It watches the ground ahead and climbs above the set altitude to stay terrain_clearance_m (default 300) over high ground, coming back down afterwards; 0 switches that off. goto - fly to lat/lon, a place (island_runway, runway...), a landed vessel, or heading + distance_m; finishes when it gets there (radius_m, default 1500) and keeps flying straight on. land - a full approach and landing: runway "ksc" (default; picks the end to approach from), ksc_09, ksc_27, island, island_09, island_27, or your own strip {"lat","lon","heading","altitude_m","length_m"} on any flat ground. It flies to a point on the extended centreline, follows the glide slope, flares, touches down and brakes to a stop; it goes around by itself if badly lined up. Optional approach_speed, glideslope (degrees, default 4), final_km (default 8), throttle (0 to 1: held instead of a speed; 0 glides, and a glide does not go around). It refuses a hand-off far faster than its approach (above 3.5 times the approach speed, at least 400 m/s): slow down first with goto and throttle 0. No speed hold ever burns monopropellant engines (the RCS's fuel). off - hand the controls back. No mode: report what is being held. Programs return at once; ksp_wait until={"program_done": true}. Speeds are airspeeds (in a weather mod's wind they differ from the speed over the ground; the nose crabs into a crosswind), picked from the wing area when you give none. Start take-offs from the runway (ksp_launch site Runway).

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `mode` | one of: `takeoff`, `cruise`, `goto`, `land`, `off`, `status` |  |
| `heading` | number |  |
| `altitude_m` | number |  |
| `speed` | number |  |
| `throttle` | number |  |
| `lat` | number |  |
| `lon` | number |  |
| `target` | text |  |
| `place` | text |  |
| `distance_m` | number |  |
| `radius_m` | number |  |
| `runway` | any | For land: a name (ksc, ksc_09, ksc_27, island, island_09, island_27) or {lat, lon, heading, altitude_m, length_m, width_m}. |
| `approach_speed` | number |  |
| `glideslope` | number |  |
| `final_km` | number |  |
| `rotate_speed` | number |  |
| `pitch` | number |  |
| `bank_limit` | number |  |
| `terrain_clearance_m` | number |  |

## Where this wiki uses it

* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
