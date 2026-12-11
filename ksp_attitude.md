# ksp_attitude

> **Changed in this fork:** parameters added: `aoa`.

*Hold attitude* · area: Flying. Made from the tool code of release `r3` (commit `6c3504c`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Point the vessel and keep it there using the bridge's own attitude controller (works on any controllable vessel, whatever its SAS level). mode: prograde, retrograde, normal, anti_normal, radial_out, radial_in, surface_prograde, surface_retrograde, up, target, anti_target, target_prograde, target_retrograde (use this to cancel speed relative to the target), maneuver, pitch_heading (give pitch above the horizon and compass heading; 90 is east), angle_of_attack (the re-entry hold for winged craft: give aoa, degrees of nose above the airflow; wings level unless roll gives a bank, positive with the right wing down; the nose follows the flight path as it steepens, which a fixed pitch does not; lower aoa flies further, higher shorter), or off. In the air, pitch_heading and angle_of_attack trim out steady loads, so a high nose holds.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `mode` (required) | text |  |
| `pitch` | number |  |
| `heading` | number |  |
| `roll` | number |  |
| `aoa` (fork) | number | For angle_of_attack: degrees above the airflow (default the present angle). |

## Where this wiki uses it

* [Jobs longer than one tool call](Jobs-longer-than-one-tool-call)
* [Limits](Limits)
* [Multiplayer](Multiplayer)
* [Playing a career](Playing-a-career)
* [The flight recorder](The-flight-recorder)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
