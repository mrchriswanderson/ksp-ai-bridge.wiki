# ksp_contracts

> **New in this fork:** upstream has no such tool.

*Contracts* · area: Career. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Career contracts. action=list shows the contracts on offer and the active ones: what each pays (advance, on completion, on failure), its deadline, and every objective with its state and, where the game holds one, the exact target (the body, the part to test, the orbit, a waypoint's coordinates); altitude and speed windows are in the objectives' titles. accept takes an offered contract (Mission Control's limit on active contracts applies); decline turns one down; cancel ends an active one and costs its failure penalties (confirm=true). Accept a contract only when the mission in hand will complete it, and say which and why with ksp_chat reply; decline or cancel only when the player asks. ksp_events reports each objective as "now met" or "no longer met" as it happens: some hold only while a condition lasts (a part test's altitude and speed windows), and the moment all of them are met at once is the moment to act (stage the part). A completed contract pays at once. In a career, list them before planning a mission: their objectives say what to fly and where, and the game marks each one done as it happens.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `list`, `accept`, `decline`, `cancel` |  |
| `id` | text | The contract: its id from list, or a unique part of its title. With list: that one contract in full. |
| `finished` | true/false | list: also the contracts already finished. |
| `confirm` | true/false | cancel: must be true, after the player has agreed. |

## Where this wiki uses it

* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
