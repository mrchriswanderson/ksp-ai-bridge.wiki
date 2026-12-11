# ksp_crew

> **New in this fork:** upstream has no such tool.

*Crew* · area: Career. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The crew. action=list shows every kerbal on the roster: role, level (0 to 5) and experience with the experience the next level needs, what the flight they are on adds when they are recovered at home, courage, stupidity, status (available, assigned) and the vessel they are on; how many of each role are free; the applicants; how many kerbals are active against the Astronaut Complex's limit, the next hire's cost and whether one can be hired now (why_not says why not). all=true adds the dead and the missing. Roles: a pilot's level gives the SAS modes (0 stability assist only, 1 prograde and retrograde, 2 normal and radial, 3 and up target and manoeuvre) and more g-tolerance; an engineer repairs wheels, parachutes and failed parts and makes drills and converters work better by level; a scientist resets experiments and adds 5% science per level. Experience comes from flights to new places, counted when the kerbal is recovered. Check the crew before planning a crewed mission: who is free for the seats, and whether the mission needs a role. hire takes an applicant by name, or the best of a role, at the space centre; in a career it costs funds. hire with new=true makes a new recruit (role, default pilot; name optional) and hires it: the way to hire under LMP, whose games have no applicants; LMP sends the new kerbal to the server and every game gets it. Hire only when the player asks or agrees: say who, why and the cost with ksp_chat reply first. Hires and promotions are reported in ksp_events. action=check (multiplayer, changes nothing): every kerbal's status in this game beside the LMP server's record of it, with the ones that differ listed first (a kerbal Missing or Assigned here but not on the server, one only in this game or only on the server). Run it after a join, a recovery or a lost craft.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `list`, `hire`, `check` |  |
| `name` | text | hire: an applicant's name, from list; with new=true, the new recruit's name (optional). |
| `role` | text | hire: pilot, engineer or scientist; the applicant of that role with the least stupidity, then the most courage. With new=true, the new recruit's role (default pilot). |
| `new` | true/false | hire: make a new recruit and hire it (under LMP there are no applicants); name gives it a name, else KSP picks one. |
| `all` | true/false | list: also the dead and the missing. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
