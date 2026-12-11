# ksp_execute_node

*Execute node* · area: Autopilots. Made from the tool code of release `r3` (commit `b7a552a`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Autopilot: fly the next maneuver node. Turns to the burn direction, time-warps to the start, burns (staging if a stage runs dry) and removes the node. Returns at once; follow it with ksp_wait until={"program_done": true}.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `warp` | true/false |  |
| `autostage` | true/false |  |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Playing a career](Playing-a-career)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
