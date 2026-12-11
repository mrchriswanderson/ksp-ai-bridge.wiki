# ksp_land

*Land* · area: Autopilots. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Autopilot: land the vessel, whatever the world. Returns at once; follow it with ksp_wait until={"program_done": true} (or put it in a flight plan). Give lat and lon, a landed vessel as target, a place, or heading + distance_m to land at a chosen spot; give nothing to come down under the track. Check a spot first with ksp_terrain (slope). Airless bodies (Mun, Minmus...): powered descent with the gear out, from a low orbit (10 to 20 km; the Mun needs about 750 m/s). Aimed, it plans and flies the de-orbit burn including the plane change, coasts, brakes to a stop over the spot and descends: expect to land within a few tens of metres. Bodies with air (Kerbin, Duna, Eve, Laythe): flies the de-orbit burn, drops everything staged before the parachutes (a capsule sheds its service module; a craft with legs or wheels keeps everything unless stage=true), holds the heat shield into the wind and opens the parachutes when it is safe. Where the air is too thin to slow the vessel in time it burns the engine until the parachutes can open, and it lands on the engine when parachutes are missing or too weak, so a lander for Duna needs parachutes plus roughly 600 m/s, and a craft with no parachutes needs a strong engine. Aimed (from orbit only), it times the de-orbit burn from a drag prediction, separates sideways-on and holds the parachutes until 3.5 km up; a capsule has landed 250 m from its target this way, but allow a kilometre or two, and more when the engine has to help on the way down. Aircraft land with ksp_fly.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `lat` | number |  |
| `lon` | number |  |
| `target` | text | A landed vessel to come down beside (name or id). |
| `place` | text | On Kerbin: launchpad, runway, island_runway... |
| `heading` | number |  |
| `distance_m` | number |  |
| `offset_m` | number | How far from the target vessel to land (default 80). |
| `clearance_m` | number | Airless, aimed: height above the spot at which to arrive and brake (default 2500). |
| `touchdown_speed` | number |  |
| `safety_factor` | number | 1.2 default; larger starts the final burn earlier. |
| `periapsis_km` | number | Atmosphere: where the de-orbit burn puts the periapsis (default 42% of the atmosphere's height, 30% when aiming). |
| `stage` | true/false | Atmosphere: drop the stages before the parachutes at entry. Default: yes for capsules, no for craft with legs or wheels. |
| `chutes` | true/false | Use parachutes (default true). |
| `engines` | true/false | Allow the engine to help (default true). |
| `deorbit` | true/false | Fly the de-orbit burn automatically when in orbit (default true). |
| `warp` | true/false |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
