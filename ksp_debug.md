# ksp_debug

> **New in this fork:** upstream has no such tool.

*Game diagnostics* · area: Session. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

What the game's own debug window (Alt+F12) shows. action=locks lists KSP's input locks: what each blocks, whether it blocks the space centre's buildings, whether it is the bridge's own; clear_lock removes one (id) or every lock (all=true), as that window's button does, when the player cannot click or type and a lock is the cause. action=log shows the game's log: errors and warnings by default (level=error for errors only, all for everything), contains=a word to look for, lines (40), since=an id for only newer lines; file=true reads the end of Player.log instead, everything since the game started. When something fails with no reason given, action=log shows the game's own errors.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `locks`, `clear_lock`, `log` |  |
| `id` | text | clear_lock: the lock's id from locks. |
| `all` | true/false | clear_lock: remove every input lock. |
| `level` | one of: `error`, `warning`, `all` |  |
| `contains` | text | log: only lines with this text. |
| `lines` | number | log: how many of the latest lines (40, up to 300). |
| `since` | number | log: only lines after this id (last_id of an earlier call). |
| `file` | true/false | log: the end of Player.log instead of the lines kept since the bridge started. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
