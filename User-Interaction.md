# User Interaction

The purpose of this page is to document how the user will interact with various elements of FlowCut.

## Keyboard Shortcuts

Context | Shortcut | Name | Description
------- | -------- | ---- | -----------
Any | <kbd>Ctrl+S</kbd> | Save | Saves the current project
Any | <kbd>Shift+Ctrl+S</kbd> | Save As | Saves the current project to a specific location
Any | <kbd>Ctrl+Q</kbd> | Quit | Quits FlowCut with a confirmation dialog
Any | <kbd>Shift+Ctrl+Q</kbd> | Force Quit | Quits FlowCut without confirmation
Any | <kbd>Shift+A</kbd> | Add | Open up the library popup to add a clip
|||
Library | <kbd>Shift+V</kbd> | Video | Filter to Video clips
Library | <kbd>Shift+A</kbd> | Audio | Filter to Audio clips
Library | <kbd>Shift+I</kbd> | Image | Filter to Image clips
Library | <kbd>Shift+T</kbd> | Text | Filter to Text clips
Library | <kbd>Shift+(1-9,0)</kbd> | Favorite (1-10) | Select favorite #1-10 (10 = <kbd>Shift+0</kbd>)
Library | <kbd>Enter</kbd> | Load Clip | Loads selected clip onto cursor slot
Library | <kbd>Shift+Enter</kbd> | Insert Clip | Inserts selected clip at playhead on active track
|||

## Timeline Cursor Behavior

Cursor | Action | Target | Result
------ | ------ | ------ | ------
Empty | Left-Click | <empty> | Move playhead and change active track
Empty | Right-Click | <empty> | Move playhead, change active track, and open library popup
|||
Empty | Left-Click | Clip | Select & move playhead
Empty | Right-Click | Clip | Effect / transition / automation popup
|||
Has Clip | Left-Click | <empty> | Insert clip at clicked location
Has Clip | Right-Click | <empty> | Insert clip at clicked location and immediately open effect / transition / automation popup
|||
Has Clip | Left-Click | Clip | Cut clip at location and splice in cursor clip
Has Clip | Right-Click | Clip | Cut clip at location and splice in cursor clip, overwriting the existing clip instead of offsetting