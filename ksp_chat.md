# ksp_chat

*Talk with the player* · area: Talking with you. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Talk with the player. They can type to you in the game's AI Bridge panel at any time, as a question (Ask), an instruction (Tell) or just a message, and it reaches you by itself: ksp_wait and ksp_warp end at once with it in "player_messages", and it is added to the end of any other tool's result. 'reply' answers: it appears in the panel's conversation and on their screen, so keep it to a sentence or three, plain words, real numbers. 'listen_s' waits that long for their next message when you have nothing else to do. A QUESTION is answered without changing anything: autopilot programs and flight plans keep running in the game while you answer, so look up what you need (ksp_vessel, ksp_structure, ...), reply, and go back to exactly what you were doing (usually the same ksp_wait). An INSTRUCTION is carried out, and overrides your plan where the two conflict: say in a reply what you are going to do, then do it. Do not leave them in silence: reply at once with a first short line when you are given something to do, and again about every 20 seconds while you work on it (a tool result says when one is due). With the ship's voice in use a reply is spoken as well as shown.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `reply` | text | What to say to the player. |
| `listen_s` | number | Wait up to this many real seconds for the player's next message (default 0: do not wait). |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Talking to the AI](Talking-to-the-AI)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
