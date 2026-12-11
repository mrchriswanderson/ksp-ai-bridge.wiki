# ksp_call_limit

*Call limit* · area: Time and long jobs · reads only, changes nothing. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

How long this client lets one tool call run, as measured by the server. action=status reports the current budget and what it is based on. action=measure makes one deliberately long, harmless call of 'seconds' (default twice the proven duration): if you receive its answer, calls of that length work and the budget is raised; if the client reports a timeout instead, that is the measurement, and the budget is lowered to stay under it. action=reset forgets what was learned.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `status`, `measure`, `reset` |  |
| `seconds` | number |  |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Limits](Limits)
* [Tools and autopilots](Tools-and-autopilots)
