# OBS Chase Cam v5.5

CSP Lua app for Assetto Corsa that renders independent camera views directly into OBS via GeometryShot. Each camera runs its own mode, settings, and rendering pipeline. You get broadcast quality multi cam setups without screen capture or window cropping.

## How It Works

The app registers OBS scene shots through CSP's OBS Integration API. Each camera gets its own GeometryShot with YEBIS antialiasing (CMAA), HDR tonemapping, and full post processing. Position calculations happen in `script.update()` and get cached. The OBS render callback only reads cached values, never recalculates. This keeps the render thread clean.

## Camera Modes

Each camera can be set to a different mode independently:

* **Chase** : GoPro style camera that follows the car with spring physics
* **Helicopter** : Aerial follow cam, great for tracking shots from above
* **Game** : Uses AC's native cameras (F6 orbital, F3 track TV)
* **Anchor** : TV broadcast cameras placed at fixed positions around the track
* **Mirror** : Passthrough mode for NeckFX, ChaseCam, or Mirror sub modes

## Per Camera Settings

Every camera stores its own configuration. FOV, mode, position offsets, shake intensity, spring parameters. Switching one camera to helicopter mode doesn't affect the others. Settings auto save every 30 seconds plus on app unload. Per car presets also auto save on the same timer.

## GeometryShot Rendering

Each shot runs through:
* YEBIS AA + CMAA for clean edges
* HDR tonemapping
* `setOpaqueAlphaFix(true)` to prevent YEBIS alpha ghosting
* `setBestSceneShotQuality()` to match main scene quality

## Installation

1. Copy `obs_chase_cam` folder to `assettocorsa/apps/lua/`
2. In Content Manager, enable the app under CSP apps
3. In CSP settings, enable **OBS Integration** under Small Tweaks
4. In OBS, add a Game Capture source pointing to Assetto Corsa

## Features

* Up to 4 independent camera streams to OBS
* Per camera mode selection (chase, helicopter, game, anchor, mirror)
* Per camera settings with auto persistence
* Per car preset saving and loading
* GeometryShot rendering with YEBIS AA and HDR
* TV camera anchor system with waypoint placement
* Spring physics camera movement
* Handheld shake simulation
* Post processing effects per camera (DOF, vignette, color grading)
* Config save/load from UI
* Track specific anchor presets with auto load
