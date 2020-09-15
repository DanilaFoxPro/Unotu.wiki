## Brief
`widget` is largely an empty husk with lots of overridable functions.

## Data

`widget` doesn't contain a lot of data. Namely `Position`, `Size`, `Layer`, `ValidityState`, and some other groups of variables, like state booleans and options.

State booleans are `bool`s like `bKeyboardFocused`, and options are `bool`s like `bKeyboardFocusable`. All variables should have descriptive comments next to them. (If some variable doesn't, and you figured out what it does -- add one.)

## Virtual Functions 
### The Important Ones
`OnRefresh()` is called each frame on 'invalid' wigets. Those are the widgets that have any 'invalidation flags' set (see [ValidityState](https://github.com/DanilaFoxPro/Unotu/blob/master/code/entities/widgets/widget.h#L27) enum). Normally `widget` validity flags are cleared after a call to `OnRefresh()` but that can be controlled via `bValidateOnRefresh` widget option.

`OnDraw()` is called every time the widget is expected to draw its geometry.

`OnTick()` is called every frame.

## Input

* `OnMousePressed()`
* `OnMouseReleased()`
* `OnMouseEnter()`
* `OnMouseLeave()`
* `OnMouseOver()` -- Called each frame the mouse cursor is colliding with the widget.
___
* `OnKeyboardFocused()`
* `OnLostKeyboardFocus()`
* `OnCharacterInput()` -- Accumulated input as a string.
* `OnKeyInput()` -- Called for each key pressed since the last frame.

## Other

Also there are functions to deal with 'widget events' and other minor non-overridable helper functions.