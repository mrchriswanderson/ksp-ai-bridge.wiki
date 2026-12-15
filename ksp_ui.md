# ksp_ui

> **Changed in this fork:** parameters added: `window`, `remember`.

*Game UI* · area: Session. Made from the tool code of release `r3` (commit `d0d8d88`): this is the text the AI reads. [All tools](Tool-reference)

## What it does

Deal with on-screen UI. action=dialogs lists open popups with their text and buttons; click_dialog presses a popup button by its label; buttons lists visible labelled buttons anywhere on screen; click presses one of those by label. Use this when ksp_status reports open_dialogs. Clean views (people watching the screen, pictures): action=hide or show with window=interface (the game's whole interface, as its F2 key; LunaMultiplayer's window goes away and comes back with it), panel (the AI Bridge panel; hidden stays hidden in later runs) or lmp (LunaMultiplayer's window; remember=true makes later runs start that way). action=minimize or expand folds the AI Bridge panel to one line or opens it. action=windows reports what is shown. Put the interface back before you need its buttons.

## Parameters

| Parameter | Type | What it is |
| --- | --- | --- |
| `action` (required) | one of: `dialogs`, `click_dialog`, `buttons`, `click`, `hide`, `show`, `minimize`, `expand`, `windows` |  |
| `label` | text | Button text to press, or a filter for 'buttons'. |
| `window` (fork) | one of: `interface`, `panel`, `lmp` | action=hide or show: what to hide or show. |
| `remember` (fork) | true/false | With window=lmp: start every later run of the game with LunaMultiplayer's window this way. |

## Where this wiki uses it

* [Tools and autopilots](Tools-and-autopilots)
* [bridge tools](bridge-tools)
