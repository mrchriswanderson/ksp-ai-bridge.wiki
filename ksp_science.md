# ksp_science

> **Changed in this fork:** parameters added: `body`, `all_experiments`.

*Science* · area: Career. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Science experiments on the active vessel. action=status lists experiments and stored data with their value; run performs every experiment possible in the current situation (or the named one) without popups; transmit sends stored data home by antenna; reset clears used experiments. action=archive (any scene, changes nothing) is the career's science archive: what has been collected and what is left on every world, with the best next results, for planning where to go. With 'body', one world in detail: each situation (landed, splashed, flying low or high, in space low or high, with the heights where they change) and experiment, the biomes still worth most. 'experiment' narrows it to one experiment (its id or part of its title); all_experiments also lists those not available yet and why (no researched part, the R&D building's level). Values are as recovered; transmitting gives less.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `status`, `run`, `transmit`, `reset`, `archive` |  |
| `experiment` | text |  |
| `body` (fork) | text |  |
| `all_experiments` (fork) | true/false |  |

## Where this wiki uses it

* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
