# Camera Modes

Each OBS camera can run a different mode independently. The mode is saved in the config as `MODE=` and persists across sessions.

## Chase

GoPro style camera that follows the car from behind. Uses spring physics for smooth movement. The camera position is offset from the car and the springs handle acceleration, braking, and lateral forces naturally. This is the default mode and what most people start with.

Good for: onboard style shots, racing footage, general purpose following.

## Helicopter

Aerial follow camera positioned above and behind the car. Higher vantage point gives a wider view of the track. Same spring physics as chase but with different default offsets. Stays elevated even through elevation changes on the track.

Good for: overview shots, showing racing lines, track layout shots.

## Game

Uses Assetto Corsa's built in camera system. F6 gives you the orbital camera that rotates around the car. F3 gives you the track TV cameras that AC already has placed around each track. The app captures whatever AC's native camera is showing.

Good for: using existing track cameras, orbital shots, when you want AC's default camera behavior.

## Anchor

TV broadcast cameras placed at fixed positions around the track. Uses the anchor system to automatically switch between cameras as the car passes through their zones. Falls back to chase mode when no anchor covers the current position.

Requires: Enable TV Cameras checkbox checked, at least one anchor placed on the track.

Good for: broadcast style coverage, replay commentary, multi angle track coverage.

See [Anchor System](Anchor-System) for full details on placement and configuration.

## Mirror

Passthrough mode with three sub modes controlled by `MIRROR_TYPE=`:

* **cockpit** : NeckFX camera. Simulates head movement inside the cockpit.
* **chase** : ChaseCam. AC's default external chase camera.
* **mirror** : Direct passthrough. Shows exactly what the mirror view sees.

Good for: secondary angle showing driver perspective, picture in picture setups, rear view overlays.
