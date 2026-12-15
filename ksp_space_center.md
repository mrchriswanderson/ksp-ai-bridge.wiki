# ksp_space_center

> **New in this fork:** upstream has no such tool.

*Space centre* · area: Career. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The space centre's buildings and the Administration building's strategies. action=buildings: each building's level and what it allows now and at the next level: the launch pad's and runway's mass and size limits, the VAB's and SPH's part limits and action groups, the Tracking Station's orbit display (patched conics), tracking and ground-station range, Mission Control's contract limit and flight planning, the Astronaut Complex's crew limit and EVA, R&D's research cost limit, the Administration's strategy limits; whether manoeuvre nodes are available (they need Mission Control's flight planning and the Tracking Station's patched conics: until then ksp_plan and a plan's "plan" step are refused, so fly burns by hand). At the space centre also each upgrade's cost after any strategy, whether it can be afforded, the game's own words for each level, and damage. action=strategies: each strategy (trading funds, science and reputation for one another, or changing costs and rewards) with its effect, its setup cost at its commitment, whether it is active or could be activated and why not; none has a time limit. Before planning a mission, check that the buildings allow the craft (mass, size, parts) and what it needs (manoeuvre nodes, EVA). Upgrades and strategies are the player's choices, and spend the career's funds, science or reputation: suggest them with ksp_chat reply, with the cost and what they unlock, and act only when the player asks or agrees. action=upgrade (building: a key from buildings, at the space centre) upgrades it as its own Upgrade button does: refused while vessels stand on it; the game takes the cost and saves. action=activate (strategy: its title; commitment_percent for a strategy with the slider, at most the building's limit) activates it as the Administration building's Accept does, opening the building first: the game takes the setup cost. action=end (strategy) ends one; its setup cost is not returned. Upgrades and the AI's strategy changes are reported in ksp_events.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `buildings`, `strategies`, `upgrade`, `activate`, `end` |  |
| `building` | text | upgrade: launch_pad, runway, vab, sph, tracking_station, mission_control, astronaut_complex, research_and_development or administration. |
| `strategy` | text | activate, end: the strategy's title, or a unique part of it. |
| `commitment_percent` | number | activate: how far to commit (in the slider's steps, 5% in a 20-step slider; at most the Administration building's limit). Default: as it stands. |

## Where this wiki uses it

* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
