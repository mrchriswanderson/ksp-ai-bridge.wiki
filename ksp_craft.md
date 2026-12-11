# ksp_craft

*Craft files* · area: Design. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Work with saved craft. action=info gives stats and the part list of the craft open in the editor (with breakdown=true also where its mass and its money are: the parts grouped by kind, heaviest first, which is what to look at when a craft is too heavy or too dear); list shows saved craft (including the stock ones); load opens one in the editor. info also gives 'preflight', the game's own pre-flight checks for the craft (see ksp_build).

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `info`, `list`, `load` |  |
| `name` | text |  |
| `breakdown` | true/false | With info: also list the parts by kind with each kind's mass, cost and share of the whole. |

## Where this wiki uses it

* [Describing a craft](Describing-a-craft)
* [Multiplayer](Multiplayer)
* [Playing a career](Playing-a-career)
* [The air and the radio](The-air-and-the-radio)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
