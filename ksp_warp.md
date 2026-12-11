# ksp_warp

*Time warp* · area: Time and long jobs. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Time warp. Give one of: to (apoapsis, periapsis, node, soi), seconds, ut, or rate (0 to 7, where 0 is normal speed). Warping to a node stops a minute before it by default (lead_s). It returns when the time is reached or a flight event occurs; a warp that outlasts this client's call budget reports "still warping" and keeps going by itself, so call it again with the same arguments until it says "arrived". On-rails warp is impossible in atmosphere or under thrust; 4x physics warp is used there. A warp by rate runs on while you think: say where it ends (to, seconds or ut, or a ksp_wait with an until). A warp while an engine burns under your throttle hold, with no program or flight plan to end it: once you think past your response time, the game drops it to 1x (Realtime AI off) or only tells you (Realtime AI on), as a flight event.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `to` | one of: `apoapsis`, `periapsis`, `node`, `soi` |  |
| `seconds` | number |  |
| `ut` | number |  |
| `lead_s` | number |  |
| `rate` | number |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [Talking to the AI](Talking-to-the-AI)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
