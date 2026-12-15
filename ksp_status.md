# ksp_status

*KSP status* · area: Session · reads only, changes nothing. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Start here. Reports whether KSP is running and where the game is: scene (main_menu, space_center, vab, sph, flight, tracking_station), current save, game time, the active vessel or the craft in the editor, and any popup dialog that is blocking the screen. bridge_build: the bridge build the game loaded (its time, as AIBridge.Core.<stamp>.bin is named). all=true also gives, in the same reply, the flown vessel's telemetry (as ksp_vessel) and the whole weather report (as ksp_weather): everything at once. mcp_release, mcp_hash, mcp_loaded, mcp_from: the MCP tool script this session runs.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `all` | true/false |  |

## Where this wiki uses it

* [About this fork](About-this-fork)
* [Home](Home)
* [Installing](Installing)
* [Multiplayer](Multiplayer)
* [The radio](The-radio)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
