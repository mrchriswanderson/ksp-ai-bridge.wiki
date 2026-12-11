# ksp_launch

> **Changed in this fork:** parameters added: `check_only`, `anyway`.

*Launch craft* · area: Design. Made from the tool code of release `r3` (commit `045909b`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Roll a craft out and start the flight. With no craft name it launches whatever is open in the editor. First the game's own pre-flight checks, as its Launch button runs them: the part count against the VAB's or SPH's level, size and mass against the pad's or runway's, experimental parts, the cost, the site working, a control source aboard. A failed check the game does not let the player launch past refuses the launch; one it does (a warning) refuses it too unless anyway=true, given only on the player's word. check_only=true runs the checks and launches nothing. Anything already sitting on the launch site is recovered first. Returns telemetry on the pad; nothing is ignited yet.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `craft` | text | Saved craft name; omit to use the editor's craft. |
| `site` | text | LaunchPad (default for VAB craft) or Runway. |
| `crew` | list | Kerbal names to put aboard. Default: KSP's automatic crew. |
| `crew_count` | number | Instead of names: so many kerbals aboard, the free ones first. Where too few are free more are hired (not in a career, where hiring costs). |
| `uncrewed` | true/false | Launch with empty seats. |
| `check_only` (fork) | true/false | Only run the pre-flight checks and say what they find; nothing is launched. |
| `anyway` (fork) | true/false | Launch despite the checks' warnings (never their stops). Only when the player has said so. |

## Where this wiki uses it

* [Multiplayer](Multiplayer)
* [Playing a career](Playing-a-career)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
