# ksp_air

*The air on the craft* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `40a31d5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

What the air is doing to the craft. IN FLIGHT it is measured: speed, Mach number, the pressure of the air on the craft, the angle the nose is off the way it flies, drag and lift, and above all air_is: "steadying" (the air pushes the nose back towards the way of flight) or "upsetting" (it pushes it further off, and only the steering is holding it), with what the craft has to steer with. worst_so_far keeps the greatest air pressure of the flight and how far off the nose got while the air pressed. Read it when an ascent wobbles or tumbles, before turning hard low down, and on the way back into the air. IN THE EDITOR it says where the lift of wings or fins acts against the centre of mass, with full tanks and with empty ones (for an aeroplane ksp_craft info has more).

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `reset` | true/false | Forget the worst of the flight so far and start again from now. |

## Where this wiki uses it

* [Home](Home)
* [The air](The-air)
* [The air and the radio](The-air-and-the-radio)
* [The flight recorder](The-flight-recorder)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
