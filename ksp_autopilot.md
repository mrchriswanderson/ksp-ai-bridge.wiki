# ksp_autopilot

*Autopilot* · area: Flying. Made from the tool code of release `r3` (commit `b7a552a`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Manage the autopilot. action=status shows what it is doing; abort stops the running program and cuts the throttle; release drops every hold (attitude, throttle, auto-staging) and hands the controls back; autostage_on / autostage_off switch automatic staging when engines burn out.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `status`, `abort`, `release`, `autostage_on`, `autostage_off` |  |

## Where this wiki uses it

* [Tools and autopilots](Tools-and-autopilots)
