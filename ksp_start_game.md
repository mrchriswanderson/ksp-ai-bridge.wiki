# ksp_start_game

*Start KSP* · area: Session. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Launch Kerbal Space Program if it is not running. Loading takes one to two minutes, longer than one call can wait, so this usually returns "still loading": poll ksp_status every 30 seconds until the scene is main_menu, then load a save with ksp_saves (or pass 'save' here when KSP is already up).

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `save` | text | Name of a save to load once the main menu is up. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
