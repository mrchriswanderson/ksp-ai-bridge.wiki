# ksp_dock

> **Changed in this fork:** parameters added: `target_part`.

*Docking* · area: Autopilots. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Docking. action=ports lists the docking ports of this vessel and of the target with their sizes and states. action=dock flies the docking with RCS: it turns this vessel's port to face the target's, flies round to a point straight out from the target port, then closes at a crawl until the ports latch; the two vessels become one. Rendezvous first (ksp_plan transfer, or rendezvous for a craft a few km away on nearly your orbit, then match_velocity at closest approach) so that the target is within about 2 km, ideally 200 m, and nearly at rest relative to you. Needs RCS thrusters, monopropellant and a free port of the same size on each vessel. A target that is turning slowly is followed round (up to about 12 degrees a second; steadier is cheaper), and roll is matched then, or whenever you give roll (degrees between the two ports' "up" marks). Returns at once; ksp_wait until={"program_done": true}. action=undock releases a docked port (the vessel becomes two; the reply names the other half). A Klaw (Advanced Grabbing Unit) holds on to a craft with no docking port: my_port="klaw", or by itself when this vessel has a Klaw and no free pair of ports fits. It is armed, turned to face a part of the target (target_part, or whichever part it meets first), and closes until it grabs on touching (below 1 m/s). action=ports lists this vessel's Klaws too; action=undock port="klaw" lets go.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `ports`, `dock`, `undock` |  |
| `target` | text | Vessel to dock with (name or id); default the current target. |
| `my_port` | text | Which of this vessel's ports to use (id or name from action=ports). |
| `target_port` | text |  |
| `port` | text | For undock: which port to release. |
| `target_part` (fork) | text | For a Klaw: which part of the target to grab (title, name or id). |
| `speed` | number | Top closing speed near the target, m/s (default 2; with a Klaw 1, at most 1). |
| `roll` | number | Match roll: degrees between the ports' up marks (0 lines them up). |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Refueling](Refueling)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
