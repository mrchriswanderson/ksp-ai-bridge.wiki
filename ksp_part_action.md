# ksp_part_action

*Part actions* · area: Flying. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Use a part's right-click menu. action=menu shows the buttons, actions and readouts the part offers right now; do presses one (e.g. "Extend Solar Panel", "Deploy Chute", "Shutdown Engine", "Decouple", "Toggle Light"); set changes a tweakable field (e.g. thrustPercentage). 'part' is an id from ksp_vessel_parts, part of a part's name, or "all" to apply to every part that offers it. In the editor it works on the open craft and shows the editor's own buttons.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `menu`, `do`, `set` |  |
| `part` (required) | text |  |
| `do` | text | Button or action label. |
| `field` | text |  |
| `value` | any |  |
| `type` | one of: `activate`, `deactivate`, `toggle` | For actions with on/off behaviour. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
