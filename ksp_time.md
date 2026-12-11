# ksp_time

> **New in this fork:** upstream has no such tool.

*Pause and slow motion* · area: Time and long jobs. Made from the tool code of release `r3` (commit `045909b`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Pause the game or slow it down (slow motion), in flight, or put it back. pause=true holds the flight until you call pause=false (or the player presses Esc); commands that wait for game time do not progress meanwhile. speed below 1 is slow motion (0.1 to 1; 1 is normal speed): it lasts until speed=1, a time warp, or the flight's end, and comes back after a pause. To speed time up use ksp_warp. Refused while the player's Realtime AI switch is on (the game then runs in real time while you think; time warp is still allowed); going on (pause=false, speed=1) is always allowed. With Realtime AI off (AI Freeze) the game already pauses by itself while you think between commands, while one of your holds or programs flies the ship: no need to pause for that. With neither, says how it is: paused and by whom, the speed, the switch. Time while you think: either way, fly so that it needs pausing as little as possible. Plan on the pad and before each manoeuvre, where nothing is pausing; hand sequences to ksp_flight_plan, which is never paused for you, so while it flies you can read data and plan the next step; keep your thinking short while one of your holds or programs flies the ship. This tool and ksp_auto_pause (the freeze's rate, a longer response time, the cap) are for the moments that need them, not routine use. Each flight's AI Freeze % (ksp_flight_data) measures this: the higher, the better.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `pause` | true/false |  |
| `speed` | number | 0.1 to 1: below 1 slow motion, 1 normal speed. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [The flight recorder](The-flight-recorder)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
