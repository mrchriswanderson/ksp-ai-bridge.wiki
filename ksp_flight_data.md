# ksp_flight_data

> **New in this fork:** upstream has no such tool.

*Flight data* · area: Records. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The flight recorder: every mission of the loaded game recorded all through its flight, kept in the game's save folder (KSP/saves/<save>/AIBridge/). action=list (default) gives each mission (launch_id, ship, outcome, its AI Freeze %: flight time over real time, time warp counting as normal speed, the game frozen for the AI not, the player's own pauses left out; its AI Warp: the real minutes in time warp and the game minutes they covered; minutes in each state) and the game's totals. summary: one mission in full. samples: its rows of data points (one a second: clock, warp, AI Freeze %, altitude, speeds, orbit, attitude, stage, fuel, dv, who flies, the AI's state; aoa_deg and sideslip_deg as the attitude hold measures them, hold_deg the angle it is set to, rho_kgm3 the air's density, in missions recorded since 2026-12-04, ...), at most 'rows' spread evenly with the event rows kept, 'columns' to pick some, from_ut/to_ut for a stretch. events: its events (staging, holds, warp, programs, funds, contracts, the game's errors), the last 'last', 'kinds' to pick some. export: writes the mission's files (samples.csv, events.jsonl, summary.json, game-log.txt; 'parts' to pick, from_ut/to_ut to cut) into the save's AIBridge/exports/ folder and gives their paths; with to_dir also copies them there (never overwriting unless overwrite=true). settings: every_s, the seconds between rows (1 to 60). 'mission' is a mission from the list ("12" the latest try of launch 12, "12-2" its second try after a revert to launch) or "current" (the mission flown now, or the latest). AI Freeze % counts from lift-off; the time on the pad is apart. Changes nothing in the game.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` | one of: `list`, `summary`, `samples`, `events`, `export`, `settings` |  |
| `mission` | text | A mission from action=list ("12", "12-2"), or "current". |
| `from_ut` | number |  |
| `to_ut` | number |  |
| `columns` | list | samples: the columns wanted (all by default). |
| `rows` | number | samples: the most rows (200 by default). |
| `kinds` | list | events: the kinds wanted (all by default). |
| `last` | number | events: the most events, the latest (50 by default). |
| `parts` | list | export: the files wanted (all by default). |
| `to_dir` | text | export: a folder to copy the files into as well (made if missing). |
| `overwrite` | true/false | export: replace files already in to_dir. |
| `every_s` | number | settings: seconds between rows, 1 to 60. |

## Where this wiki uses it

* [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze)
* [The flight recorder](The-flight-recorder)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
