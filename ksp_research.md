# ksp_research

> **New in this fork:** upstream has no such tool.

*Research* · area: Career. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Career and science research. action=list shows the save's science, the nodes researched, the nodes that can be researched next (each with its science cost, whether it can be researched now and why not, and the parts it gives with their entry costs), and the researched parts not yet bought; with id, one node in full (its parents and children); with part, the node that gives that part (a part that ksp_parts marks locked); all=true lists every node. research spends science on a node, as the R&D building does; buy spends funds on a researched part (in games where parts are not bought with their research). Both work at the space centre or in the VAB/SPH. Research or buy only what the mission in hand needs, and say what and why with ksp_chat reply first; anything else is the player's choice.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `list`, `research`, `buy` |  |
| `id` | text | A node: its id from list (e.g. basicRocketry), or a unique part of its title. |
| `part` | text | A part, as ksp_parts names it. list: the node that gives it; buy: the part to buy. |
| `all` | true/false | list: every node in short. |

## Where this wiki uses it

* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
