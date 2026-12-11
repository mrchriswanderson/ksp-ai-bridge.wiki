# ksp_flight_save

*Save, revert, recover* · area: Time and long jobs. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Save points and endings for a flight. quicksave / quickload store and restore the flight under 'name' (do this before anything risky); revert_to_launch puts the craft back on the pad; revert_to_editor returns to the VAB with it; recover retrieves a vessel that has landed or splashed down on Kerbin and returns to the Space Center. In multiplayer (ksp_status shows "multiplayer" connected: LunaMultiplayer) there is no quicksave or quickload, and a revert only of the craft launched in this flight, before switching to another; the bridge refuses the rest and says why.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `quicksave`, `quickload`, `revert_to_launch`, `revert_to_editor`, `recover` |  |
| `name` | text |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
