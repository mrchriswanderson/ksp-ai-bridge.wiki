# ksp_events

*Flight events* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Things that happened in flight since an event id: staging, lift-off, parts destroyed, crashes, situation changes, sphere-of-influence changes, autopilot program results. Telemetry includes last_event_id; pass it back as 'since' to get only what is new.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `since` | number |  |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Playing a career](Playing-a-career)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
