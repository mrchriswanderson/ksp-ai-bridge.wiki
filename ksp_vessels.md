# ksp_vessels

> **Changed in this fork:** parameters added: `crew_ok`, `new_name`, `type`.

*Vessels and targets* · area: Telemetry. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Other vessels. action=list shows every vessel in the save with an id, and for each launch its date (launched, launched_ut), mission_time and crew ("not launched" while it stands on its pad or runway); target sets the navigation target to a vessel or body ('none' clears it); switch takes control of another vessel; show opens the tracking station on a vessel, selected with the camera on it (from the space centre or a flight, which the game saves first; refused while the autopilot or a flight plan flies: then ksp_screenshot with view=map and focus=<its name> shows it from the flight). 'name' may be the vessel's name or, when several share a name, its id from the list. rename sets a craft's name (new_name) and type (type), as the game's Rename Vessel does; name says which craft (default the one flown). At a dock the game keeps the craft of the higher type (station over ship over probe), then the heavier: make a station's core type station before others dock to it. Under LunaMultiplayer only the craft you fly can be renamed. terminate and recover do what the tracking station's Delete and Recover do, for any craft but the one flown (name: its exact name or its id; the station is opened on it): terminate removes it from the save and, under LunaMultiplayer, from the server; with crew aboard it is refused unless crew_ok=true, and the refusal says what happens to them (missing, then back after the respawn time if respawn is on; lost if not). Always ask the player before crew_ok. recover brings a craft landed or splashed down on Kerbin home with its crew (the one flown: ksp_flight_save recover). Both refuse a craft another player controls.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `list`, `target`, `switch`, `show`, `rename`, `terminate`, `recover` |  |
| `name` | text |  |
| `include_debris` | true/false |  |
| `crew_ok` (fork) | true/false | For terminate: the player agrees that the crew aboard go missing (or are lost when respawn is off). |
| `new_name` (fork) | text | For rename: the new name (leave out to keep it). |
| `type` (fork) | one of: `station`, `base`, `ship`, `lander`, `rover`, `plane`, `probe`, `relay`, `debris` | For rename: the craft's type. |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
