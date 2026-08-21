# Settings and Shortcuts

## Audio Controls

The audio controls apply to the exported video:

- **Volume**: Adjust the level from 0% to 200%.
- **Normalization**: Enable simple normalization when the source audio level needs basic leveling.

A volume of 0% produces a silent output track when audio is included. A value above 100% increases the level and may make clipping more likely on already loud material, so review the result after export.

The export confirmation reports whether the source contains audio.

## Preview Controls

The preview transport provides:

- Play and pause.
- Normal and slower preview speed.
- Current time and total duration.
- Timeline-based seeking.

Preview speed changes affect playback inspection only. They do not change the speed of the exported video.

## Keyboard Shortcuts

Keyboard shortcut behavior is configurable through the shortcut settings UI. Shortcut assignments should be checked in the application because available actions and defaults may change as the editor evolves.

When a shortcut does not work:

1. Confirm that the editor has focus.
2. Open shortcut settings and check the current assignment.
3. Look for conflicts with a browser, desktop environment, or Electron menu shortcut.
4. Restore the default assignment if the configured key is difficult to enter.

## Resolution and Crop Settings

Resolution behavior is selected during the export preparation. Use original resolution when the output must match a known delivery size. Use crop resolution when avoiding unnecessary upscaling is more important.

Crop values can be reviewed in the export confirmation before processing begins. See [[Crop Editing]] for the coordinate model and preview behavior.

## Recommended Review

Before a long export, confirm:

- Preview speed is set back to normal if you want to inspect timing naturally.
- Volume and normalization match the intended output.
- Crop resolution is appropriate for the destination.
- Shortcuts have not been changed accidentally.
