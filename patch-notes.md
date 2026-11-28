# Patch 0.0.1: MATCH Button

## UI changes
- **Removed:** the floating "WZ" orb, along with its drag, fade, auto-hide and snap-to-edge behavior.
- **Added:** a MATCH button, fixed bottom-right. It's 118×42 dp with an orange gradient and rounded corners, and it never moves or fades.
- **Panel position:** the options panel now opens bottom-right above the MATCH button instead of centered full-screen.
- **Panel size:** capped at 620×430 dp and always fits the screen height.
- **Panel animation:** the panel slides up and fades in over 220 ms, and fades out over 160 ms. The old spring-from-orb animation is gone.
- **In-match behavior:** the MATCH button hides while a match is running and returns at the menu.
- **Button state:** it dims slightly while the panel is open.

## Fixes
- Fixed a duplicate `View` declaration in `refreshUi()` that would have broken the script on load.
- Fixed `showForActivity()` still checking the removed orb, which would have thrown when the UI attached.
- Panel height now accounts for the button's margin, so it can't run off short landscape screens.

## Code cleanup
- Removed the ball-drag Java class.
- Removed `ball`, `ballDrag` and `ballHidden` from state.
- Removed the `BALL_IDLE`, `BALL_FAINT` and `BALL_HIDE_MS` constants and the `scheduleBallHide()` and `showBall()` functions.

## Unchanged
- The Match and Graphics tabs, PLAY and RESTART & PLAY, Export Logs, Reset Tab and the panel drag handle.

## Known issues
- Not yet tested on the device beyond confirming the orb is gone.
- Tournament Player difficulty is not applied. The rename is planned for the next patch, and the AI boost depends on discovery data.



