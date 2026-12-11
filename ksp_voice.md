# ksp_voice

*Ship's voice* · area: Voice edition. Made from the tool code of release `r3` (commit `66d66ca`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The ship's voice (voice edition). action=on makes the ship's computer call out the flight by itself in a spoken voice inside the game (lift-off, staging, orbit, burn countdowns, height call-outs, warnings), whoever is flying; detail quiet|normal|chatty sets how much it says; action=off stops it. action=say speaks 'text' in the same voice: use it for what the automatic call-outs cannot know (a plan, an answer to the player, a decision), one or two short sentences. action=listen waits for the player to say something (they hold the talk key in the game, Y by default) and returns the words; it returns "nothing yet" when this client's call budget ends, so call it again. action=set changes voice, speed, effect (ship|radio|none), volume, detail or the talk key; action=voices lists the voices; action=stop silences it; action=status shows what is installed. Speech runs on the player's computer (Kokoro and Whisper after ./setup_voice.sh, otherwise the operating system's voice and no listening).

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `status`, `on`, `off`, `say`, `listen`, `set`, `voices`, `stop` |  |
| `text` | text | What to say (action=say). |
| `interrupt` | true/false | Cut off whatever is being said (action=say). |
| `detail` | one of: `quiet`, `normal`, `chatty` |  |
| `voice` | text | A voice name from action=voices. |
| `speed` | number | 0.5 to 2, default 1. |
| `effect` | one of: `ship`, `radio`, `none` |  |
| `volume` | number | 0 to 1. |
| `key` | text | Push-to-talk key in the game, a Unity key name such as Y, B, F8 or RightControl. |
| `engine` | one of: `auto`, `kokoro`, `system` |  |

## Where this wiki uses it

* [Limits](Limits)
* [Tools and autopilots](Tools-and-autopilots)
* [Voice edition](Voice-edition)
* [What has been flown](What-has-been-flown)
