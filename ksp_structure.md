# ksp_structure

*Structure and strain* · area: Telemetry · reads only, changes nothing. Made from the tool code of release `r3` (commit `d82e8f5`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

How well the craft is holding together. IN FLIGHT it is measured: each joint's pull and twist against what breaks it (percent_of_breaking), how far the craft is bent at each joint, the hottest parts, and g-force and pressure against the weakest part's limit, with the worst of the whole flight so far (worst_so_far: read that, since a joint is strained hardest for a few seconds you were not looking). Check it after lift-off, after maximum dynamic pressure and after a hard burn; if a joint has passed 60 percent, fly more gently and strengthen that joint in the next design. IN THE EDITOR it is an estimate of the same for the craft as built, for every stage (its thrust on what it carries, as it lights and at the end of its burn), with struts, autostruts and closed fairings counted as the game makes them: use it after ksp_build to find the weak joint before launching, add struts, a wider decoupler or autostrut there, and build again to see that it worked.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `limit` | number | How many of the worst joints to list (default 6). |
| `part` | text | Only joints of parts whose name contains this. |
| `reset` | true/false | Forget the worst of the flight so far and start again from now. |

## Where this wiki uses it

* [Structure and strain](Structure-and-strain)
* [The long description](The-long-description)
* [Tools and autopilots](Tools-and-autopilots)
