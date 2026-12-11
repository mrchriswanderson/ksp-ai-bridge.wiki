# ksp_goto

*Change scene* · area: Session. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Change scene: space_center, vab (rocket editor), sph (plane editor), tracking_station or main_menu. Leaving a flight only works when KSP can save it (landed or in a stable orbit with engines off); otherwise use ksp_flight_save with action recover or revert.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `scene` (required) | one of: `space_center`, `vab`, `sph`, `tracking_station`, `main_menu` |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
