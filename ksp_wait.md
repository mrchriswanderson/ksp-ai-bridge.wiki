# ksp_wait

*Wait* · area: Time and long jobs · reads only, changes nothing. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Wait in real time until something happens, instead of polling. Returns as soon as any condition in 'until' holds, a flight event occurs (staging, explosion, SOI change, a program or flight-plan step ending), or timeout_s passes; the reply says which, with brief telemetry and every event since your last call. Conditions: program_done (true), ut, altitude_above, altitude_below, apoapsis_above, apoapsis_below, periapsis_above, periapsis_below, time_to_apoapsis_below, time_to_periapsis_below, vertical_speed_above, vertical_speed_below, speed_above, speed_below (surface speed), height_above_ground_below, dynamic_pressure_below, situation (e.g. "LANDED" or ["LANDED","SPLASHED"]), body, node_in_below, fuel_below (true: engines flamed out), distance_to_target_below, scene, sequence_done (true: the flight plan has ended). Also <value>_above and <value>_below for any value watch knows (below), e.g. dv_left_below, stage_dv_left_below, mach_above, g_force_above, warp_rate_above; each met says the value read. The conditions of one 'until' are "any of": the first that holds ends it. "all": {...} holds only when every condition inside it does, e.g. {"all": {"altitude_above": 10000, "surface_speed_above": 300}}. A burn moves the apsides: a stop on time_to_apoapsis_below or time_to_periapsis_below during a burn may never come (the burn pushes that apsis away). End a burn on dv_left_below, the other apsis (e.g. periapsis_above) or program_done. Example: {"until": {"program_done": true}, "timeout_s": 600}. Ask for as long as you like (up to an hour): the server knows how long this client lets a call run and returns "timeout" when that budget ends, so simply call again. The budget grows as longer calls prove to work. watch: values sampled all through the wait and given back as series ("watched": t_s and one list per value, at most 120 samples), to see how a climb or a burn went and not only where it ended: altitude, height (above the ground), surface_speed, orbital_speed, vertical_speed, apoapsis, periapsis, time_to_apoapsis, time_to_periapsis, mach, dynamic_pressure (kPa), throttle, thrust (kN), mass (t), pitch, heading, roll, g_force, distance_to_target, relative_speed (to the target), dv_left, stage_dv_left (the stage now firing), warp_rate (1 normal, 2 to 4 physics warp, 5 and up on rails). It also ends when you can no longer act: the player paused the AI or took the controls, or the flight was left (stopped_because says which); tell the player, and wait for them before acting again. A wait on distance_to_target_below ends when there is no target (a dock, a decouple, a crash, a recovery or LunaMultiplayer rebuilding the craft drops it): set it again with ksp_vessels target. In multiplayer it ends too when another player writes in the server chat (the lines are in "server_chat"). Events include "no thrust" (the throttle up and no thrust for 3 s, with why) and each engine's "flameout". events_not_shown: how many events since your last call are not in the reply (ksp_events since=... gives the last 100). A command that starts a program while another runs replaces it, and its reply says so ("replaced").

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `until` | object | Conditions, any of which ends the wait; "all": {...} holds only when every condition inside it does. |
| `timeout_s` | number | Real seconds to wait at most (default 120). The reply's call_budget_s tells you how long one call can currently last. |
| `stop_on_event` | true/false | Return early on any new flight event (default true). |
| `watch` | list | Values to sample through the wait, e.g. ["altitude", "apoapsis", "pitch"]. |
| `every_s` | number | Real seconds between samples (default: the wait over 40). |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Multiplayer](Multiplayer)
* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [Refueling](Refueling)
* [Talking to the AI](Talking-to-the-AI)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
