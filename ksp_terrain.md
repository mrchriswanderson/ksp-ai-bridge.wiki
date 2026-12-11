# ksp_terrain

*Terrain at a spot* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

What the ground is like at a spot: terrain height, slope (and whether that is fit to land on), biome, distance and bearing from the vessel, and, near the vessel, any building or runway standing there. Give lat and lon (and body when no vessel is being flown), a landed vessel as target, a place (launchpad, runway, runway_west, runway_east, island_runway), or heading + distance_m from the vessel; nothing at all means the ground under the vessel. Use it to choose a landing site or check a route.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `lat` | number |  |
| `lon` | number |  |
| `body` | text |  |
| `target` | text |  |
| `place` | text |  |
| `heading` | number |  |
| `distance_m` | number |  |

## Where this wiki uses it

* [Tools and autopilots](Tools-and-autopilots)
* [What has been flown](What-has-been-flown)
* [bridge tools](bridge-tools)
