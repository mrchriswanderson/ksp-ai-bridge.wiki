# ksp_raw

*Raw bridge call* · area: Anything else. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Escape hatch: call any AI Bridge command directly. method="help" lists every command with its parameters. Use the dedicated tools when one fits.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `method` (required) | text |  |
| `params` | object |  |
| `timeout_s` | number |  |

## Where this wiki uses it

* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
