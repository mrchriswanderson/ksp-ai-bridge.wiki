# ksp_auto_pause

> **New in this fork:** upstream has no such tool.

*Auto pause* · area: Time and long jobs. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

How the game waits for you while you think, for this flight (AI Freeze). With the player's Realtime AI switch off: when your last command ends and no new one starts within response_s (1.5 s by default), while one of your holds or programs flies the ship (not during a flight plan or time warp, on the pad, or after the player takes the controls), the game is held at rate until your next command begins, at most cap_s (the game's, a minute by default). rate 0 (the default) is a full pause; 0.1 to 1 is slow motion instead (1: normal speed, no hold). response_s is 0.5 to 15 s; cap_s 10 to 300 s. on=false: no hold at all this flight. The rules themselves (no hold on the pad, in warp, during a plan, or with nothing of yours flying) are not yours to change. Everything goes back to the defaults when the flight ends (leaving flight, a revert, a quickload). With Realtime AI on the game is never held: turning it on is refused (on=false is allowed). With nothing given, says how it is set.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `on` | true/false |  |
| `rate` | number | 0: a full pause while you think (default); 0.1 to 1: slow motion instead. |
| `response_s` | number | 0.5 to 15: seconds after your last command before the rate begins (default 1.5). |
| `cap_s` | number | 10 to 300: the longest the game is held while you think, this flight (the game's by default, 60). |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
