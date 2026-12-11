# About this fork

This wiki belongs to a fork of [KSP AI Bridge](https://github.com/IshiakiZ/ksp-ai-bridge). This page is for readers who know the original project (upstream): what is different here, why, and where to find each change in the code.

## The base

- **Upstream:** KSP AI Bridge 0.11.0 by Ishiaki, commit `1e730cd` (2026-11-22). The fork started from that commit and has taken nothing from upstream since.
- **Versions:** the plugin keeps upstream's version number (0.11.0); the fork's own version is 0.11.1, followed by its release: `r1`, `r2`, `r3`, `r4-pre` for a test build. [`ksp_status`](ksp_status) gives it as `bridge_release`, and the panel's title shows it ("v0.11.1 r4-pre").
- **Branches:** `r3` is the release branch (this wiki is published from it), `r4` the work branch; each release has its own branch. Builds handed out for testing are pre-releases on the repository's [Releases](https://github.com/mrchriswanderson/ksp-ai-bridge/releases) page.
- **Multiplayer:** the multiplayer parts work with this project's [LunaMultiplayer fork](https://github.com/mrchriswanderson/LunaMultiplayer), released under the same names (r1, r2 ...).

## What is different, by area

| Area | What the fork adds or changes | Read more |
| --- | --- | --- |
| Career | Contracts, research, world firsts, the crew roster and hiring, the space centre's buildings and strategies, the science archive, each with its own tool | [Playing a career](Playing-a-career) |
| Multiplayer | Play on a LunaMultiplayer server: the players and their time, the server's chat, the warp gate and the time keeper, locks, a master game that holds the career, joining by itself | [Multiplayer](Multiplayer) |
| Time | How the game waits while the AI thinks (Realtime AI and AI Freeze), pausing and slow motion | [Realtime AI and AI Freeze](Realtime-AI-and-AI-Freeze) |
| Records | The flight recorder: every mission recorded all through its flight | [The flight recorder](The-flight-recorder) |
| Refueling | Moving resources between a craft's tanks | [Refueling](Refueling) |
| Building | Checks before a launch: every part must touch the part it is attached to, whether the air keeps a rocket pointed into the airflow, stacks that would fold back | [Describing a craft](Describing-a-craft), [Structure and strain](Structure-and-strain) |
| Flying | Autopilot fixes and guards found in testing: burns across several stages, warps that stop before the air, heat reported as it rises, landings that settle over the spot, flight plans of up to 600 steps with `require`, `until` and `abort_if` | [Tools and autopilots](Tools-and-autopilots), [Jobs longer than one tool call](Jobs-longer-than-one-tool-call) |
| Testing | Simulation mode (`ksp_sim`), offline only: put a craft in the state a test needs in seconds | the tool's own description |
| Oversight | A setting for whether a human confirms warnings, costs and career choices, or the AI goes ahead on its own | `CHANGELOG.md`, release r3 |
| For the AI | Guides written for the AI that flies: which tool for which job, and the traps already hit | [AI guides](AI-Guides) |

What each release added, item by item: `CHANGELOG.md` in the repository.

## Tools added and changed

**Tools the fork added** (12; upstream 1e730cd had 43, this release has 55):

| Tool | What it does |
| --- | --- |
| [`ksp_auto_pause`](ksp_auto_pause) | How the game waits for you while you think, for this flight (AI Freeze). |
| [`ksp_contracts`](ksp_contracts) | Career contracts. action=list shows the contracts on offer and the active ones: what each pays (advance, on completion, on failure), its deadline, and every objective ... |
| [`ksp_crew`](ksp_crew) | The crew. action=list shows every kerbal on the roster: role, level (0 to 5) and experience with the experience the next level needs, what the flight they are on adds ... |
| [`ksp_debug`](ksp_debug) | What the game's own debug window (Alt+F12) shows. |
| [`ksp_flight_data`](ksp_flight_data) | The flight recorder: every mission of the loaded game recorded all through its flight, kept in the game's save folder (KSP/saves/<save>/AIBridge/). |
| [`ksp_milestones`](ksp_milestones) | The world firsts (milestones) of the game (a sandbox game keeps them too, without pay): the firsts done (first launch, reaching space, the records, the landings at ... |
| [`ksp_multiplayer`](ksp_multiplayer) | Multiplayer: the server, the other players, their time and the chat |
| [`ksp_research`](ksp_research) | Career and science research. action=list shows the save's science, the nodes researched, the nodes that can be researched next (each with its science cost, whether it ... |
| [`ksp_resources`](ksp_resources) | The flown craft's resources, and moving them between its tanks: refueling. |
| [`ksp_space_center`](ksp_space_center) | The space centre's buildings and the Administration building's strategies. |
| [`ksp_time`](ksp_time) | Pause the game or slow it down (slow motion), in flight, or put it back. |
| [`ksp_universe`](ksp_universe) | Everything in the game, read from any scene; never switches craft. |

**Upstream tools that gained parameters:**

| Tool | Parameters added |
| --- | --- |
| [`ksp_attitude`](ksp_attitude) | `aoa` |
| [`ksp_dock`](ksp_dock) | `target_part` |
| [`ksp_flight_plan`](ksp_flight_plan) | `abort_if`, `all` |
| [`ksp_launch`](ksp_launch) | `anyway`, `check_only` |
| [`ksp_science`](ksp_science) | `all_experiments`, `body` |
| [`ksp_ui`](ksp_ui) | `remember`, `window` |
| [`ksp_vessels`](ksp_vessels) | `crew_ok`, `new_name`, `type` |

(Not compared: [`ksp_screenshot`](ksp_screenshot), whose parameter lists are built in code. Changes inside a tool, such as a new `action` or a new behaviour, are in `CHANGELOG.md` and the tool's own description.)

## Finding a change in the code

Every place where the fork changed upstream's code carries a comment that starts with `FORK:`, for example:

```
// FORK: cs18 -- A: any watched value's _above or _below, and "all": {...}; upstream: the 23 names only
```

- The name after `FORK:` is the change: `csNN` is a change set (a planned feature; `(n)` numbers its parts), `R4-NN` an issue found in testing and fixed in release r4.
- `(rN)` is the release the change came in.
- `upstream:`, where given, says what the original code did.

To list them: `git grep -n "FORK:"` in a clone (or your editor's search). To see every change at once: `git diff 1e730cd origin/r3 -- src mcp`.

In the code of this release (branch `r3`, commit `40a31d5`): **378 FORK markers in 55 files** (earlier, without a release in the marker: 378).

## This wiki compared with upstream's

- Upstream's wiki is kept in the repository, unchanged except for formatting (each paragraph on one line, page links naming their files), in the folder `wiki-orig/`; this wiki's source is the folder `wiki/`.
- Each page here says at its top whether it is new in this fork or changed from upstream's page, with a link to upstream's. A page without that note is upstream's page as it was.
- In the tool tables, **(fork)** marks a tool or a parameter that the fork added.
