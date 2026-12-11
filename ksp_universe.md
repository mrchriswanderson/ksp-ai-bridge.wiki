# ksp_universe

> **New in this fork:** upstream has no such tool.

*Everything in the game*. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Everything in the game, read from any scene; never switches craft. action=list (default): every craft, debris and kerbal on EVA (asteroids and flags with kinds=["all"] or ["asteroid","flag"]), one row each with the same keys: guid (the key: KSP's own vessel id, in every save with or without LunaMultiplayer, the same as the LMP server's file name, stable across reloads), id (the persistent id, as ksp_vessels; may change on reload under LMP), name, kind, body, situation, owner (the player flying it, under LMP), parts, crew, altitude_m, speed_ms (orbital), orbit (ap_m, pe_m, inc_deg, period_s, next: the next apsis or "reaches the surface in about N s"), or lat/lon when landed; from_you (distance_m, bearing such as "ahead, 3° above", closing_ms: negative means closing) for objects on the flown craft's world; resources as amount/capacity for stations and bases (resources="amounts" for every row); sum, a short hash of parts, crew, orbit and resource amounts: two games' copies of a craft agree when their sums match. Filters: kinds (craft, station, base, debris, eva, asteroid, flag, all), body, owner, near (a craft) with within_m (default 2500). fields="full" adds orbital elements, the next SOI change, biome, crew names, and nodes (each maneuver node: ut, in_s, prograde, normal, radial, total delta-v). format="table" gives a Markdown table for logs and status files. action=snapshot keeps the inventory now in the save (label; the last 50 are kept); the bridge takes one by itself before and after a forced sync. action=delta: what changed between two snapshots (from, to: ids from history, or "last" and "now", the defaults): appeared, removed, docked, undocked, orbit_changed, situation_changed, renamed, owner_changed, parts_changed, and moved_only (objects that only moved along their orbits, as every object does in a warp or a sync). action=history lists the snapshots. source="server" (with action=list): the LunaMultiplayer server's own record instead of this game's copy, the final word whatever time this game is at (needs the fork's lmp-cs24 in the game and the server): subspaces with their times and players, players, vessels (guid, name, situation, body, control/update lock holders, parts, crew, stored orbit, resource totals with locked tanks), kerbals (state from the server's files), locks; sections narrows it (e.g. "vessels,kerbals"). action=parts: one craft's parts (craft: its name or guid) with each part's resources (amount, max, and flow "on" or "locked"), from its live parts when it is loaded or its saved snapshot otherwise, never switching; part narrows it (an id, or part of a name or title), resource to one or more resources.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` | one of: `list`, `snapshot`, `delta`, `history`, `parts` |  |
| `kinds` | list |  |
| `craft` | text |  |
| `part` | text |  |
| `resource` | list |  |
| `source` | one of: `game`, `server` |  |
| `sections` | text |  |
| `timeout_s` | number | source=server: how long to wait for the server's reply (default 10, at most 60). |
| `body` | text |  |
| `owner` | text |  |
| `near` | text |  |
| `within_m` | number |  |
| `fields` | one of: `short`, `full` |  |
| `resources` | one of: `amounts` |  |
| `format` | one of: `json`, `table` |  |
| `limit` | number |  |
| `label` | text |  |
| `from` | text |  |
| `to` | text |  |
