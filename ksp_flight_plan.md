# ksp_flight_plan

> **Changed in this fork:** parameters added: `abort_if`, `all`.

*Flight plan* · area: Time and long jobs. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Hand the game a whole sequence of commands to carry out by itself. Each step runs when the one before has finished, including any autopilot program it started, so a mission leg needs one call instead of dozens, and it keeps running even if you are not waiting on it. action=start with 'steps': a list of {"do": <command>, ...its parameters}, at most 600 steps (split a longer mission into plans run one after another). Commands are the bridge's own (list them with ksp_raw method="help"): launch, ascent, set_target, plan, execute_node, warp, land, quicksave, control, attitude, part_do, science_run, dock, undock, drive, fly, eva, recover, and "wait". A step may add "until": {conditions as in ksp_wait} to hold until they are met, "timeout_s" (default 1800), and "optional": true to carry on if it fails. The plan stops at the first failed step. For part_do give the button as "action" (e.g. {"do":"part_do","part":"all","action":"Extend"}), since "do" names the command. Checks, done by the game in the frame a value crosses its mark, at any warp, while you think (conditions as in ksp_wait, the watched values included): "require": {...} on a step is checked once before it runs, and every condition in it must hold, or the step fails saying what was read (e.g. {"require": {"dv_left_above": 400}}). "abort_if": {...} on a step is checked every frame while it runs (its command, a warp, its program, its until), and on the plan itself (beside 'steps') all through every step: any one met is the safe stop (warp to 1x, the running program stopped, the throttle held at 0, the attitude hold kept) and the plan ends as failed, optional or not, with what fired, the value read and what was done, as a flight event that ends your ksp_wait; set the warp again yourself if you still want it. Before a burn or a warp, say where it ends (until or abort_if) and check the fuel with require: then it stops on time even while you think. Example burn: [{"do":"attitude","mode":"retrograde"},{"do":"control","throttle":0.3,"require":{"dv_left_above":400}, "until":{"periapsis_below":30000},"abort_if":{"stage_dv_left_below":20}},{"do":"control","throttle":0}] A "wait" step whose until is not met within its timeout_s (real seconds) fails, and so ends the plan unless it is optional. timeout_s may be as short as 0.1 s; for a small burn stop on a measured value (until) rather than a time. A staging step waits out the game's staging cool-down and a warp still slowing (up to 5 s); a warp step ends once the warp is back to 1x. A quickload or a revert ends a running plan and its autopilot program; start a new one for the loaded flight. A plan flies the craft it started with (through staging, a dock, and steps that switch, such as eva or switch_vessel): if another craft is taken some other way (a click in the game, a kerbal's EVA), the plan ends before its next step; only the warp is stopped. Example to reach Mun orbit: [{"do":"launch","craft":"Mun Lander I"},{"do":"ascent","altitude_km":80},{"do":"set_target","name":"Mun"}, {"do":"plan","maneuver":"transfer"},{"do":"execute_node"},{"do":"warp","to":"soi"}, {"do":"plan","maneuver":"circularize","at":"periapsis"},{"do":"execute_node"},{"do":"quicksave","name":"mun_orbit"}] Then ksp_wait until={"sequence_done": true}. action=status shows each step's result; abort stops it.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `start`, `status`, `abort` |  |
| `name` | text |  |
| `steps` | list | Steps for action=start. |
| `abort_if` (fork) | object | Conditions checked every frame all through the plan: any one met is the safe stop and the plan ends as failed. |
| `all` (fork) | true/false | action=status: list every step (by default a plan of more than 40 steps shows the counts, the last finished steps, the current one and the next ten). |

## Where this wiki uses it

* [A model on your own computer](A-model-on-your-own-computer)
* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Multiplayer](Multiplayer)
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
