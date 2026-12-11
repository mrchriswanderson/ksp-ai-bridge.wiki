# ksp_comms

*Radio and its reach* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `045909b`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

The craft's radio, in the editor or in flight: its aerials and what they add up to, how far that reaches the tracking station or a craft like itself, and heard_from: for every world, whether a craft there would still be heard at its nearest and at its farthest ("always", "only when near", "never"). In flight also the signal now and the path it takes home. Use it in the editor before sending a probe anywhere: a probe that is never heard cannot be steered (where the save needs a signal for that) and cannot send its science home. The reply says whether this save needs a signal at all.

No parameters.

## Where this wiki uses it

* [Home](Home)
* [The air and the radio](The-air-and-the-radio)
* [The long description](The-long-description)
* [The radio](The-radio)
* [Tools and autopilots](Tools-and-autopilots)
