# ksp_screenshot

*Screenshot* · area: Session · reads only, changes nothing. Made from the tool code of release `r3` (commit `16d58f0`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Look at the game. Returns the current frame as an image; optionally moves the camera first. Use it to check a craft you built, confirm an orbit in the map view, or see what a popup says. Telemetry tools are cheaper and more precise for numbers.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `view` | one of: `flight`, `map` | In flight: the normal chase view or the orbital map. |
| `fit` | true/false | Frame the whole craft (editor and flight view). |
| `distance` | number | Camera distance in metres (map view: larger numbers, e.g. 5000 shows a low orbit, 100000 the Mun's orbit). |
| `pitch` | number | Camera elevation in degrees. |
| `heading` | number | Camera compass direction in degrees. |
| `focus` | text | Map view and the tracking station: a body name, 'vessel' (the active one), or any vessel's name or id from ksp_vessels list to centre on (in the tracking station it is selected too). |
| `max_width` | number | Image width in pixels, default 800. |

## Where this wiki uses it

* [Limits](Limits)
* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
