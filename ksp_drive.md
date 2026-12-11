# ksp_drive

*Drive rover* · area: Autopilots. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Autopilot: drive a rover over the ground to a spot and stop there with the brakes on. Give lat and lon, a landed vessel as target, a place (launchpad, runway...), or heading + distance_m. It learns which way this rover's wheels drive and steer, holds 'speed' (default 8 m/s; rovers flip when turned fast), and finds its own way round buildings, other vessels, steep banks and drops, backing up when it has to. If it ends up boxed in it stops and says what is in the way. Returns at once; ksp_wait until={"program_done": true}. Needs powered wheels and electric charge.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `lat` | number |  |
| `lon` | number |  |
| `target` | text |  |
| `place` | text |  |
| `heading` | number |  |
| `distance_m` | number |  |
| `speed` | number | m/s, default 8. |
| `stop_distance_m` | number | How close counts as arrived (default 5; 25 for a vessel). |

## Where this wiki uses it

* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
