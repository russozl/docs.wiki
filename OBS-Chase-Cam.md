# OBS Chase Cam

CSP Lua app for Assetto Corsa that renders independent camera views directly into OBS via GeometryShot. Each camera runs its own mode, settings, and rendering pipeline. You get broadcast quality multi cam setups without screen capture or window cropping.

## How It Works

The app registers OBS scene shots through CSP's OBS Integration API. Each camera gets its own GeometryShot with YEBIS antialiasing (CMAA), HDR tonemapping, and full post processing. Position calculations happen in the update loop and get cached. The OBS render callback only reads cached values, never recalculates. This keeps the render thread clean.

## Tabs

| Tab | What it does |
|-----|-------------|
| **Cameras** | Camera management, mode selection, per camera position/rotation/lens/shake, sub settings for ChaseCam/NeckFX/Helicopter, presets save/load |
| **Anchors** | Waypoint placement, create/edit/delete anchors, import/export. See [Anchor System](Anchor-System) |
| **Debug** | Debug visualization, anchor rendering toggles |
| **Performance** | FPS/CPU stats, quality presets, render feature toggles, LOD override, draw distance, graphics override |
| **Settings** | Keyboard hotkey binding, gamepad button binding, player cycling with AFK detection and traffic filtering |
| **Monitor** | External monitor output via OBS WebSocket, companion app, auto setup, monitor/source selection |
| **Direct** | Direct mirror window without OBS, launch/close, camera selection, resolution presets, FPS limit |
| **Remote** | Android remote control app connection, WebSocket sync, joystick input display |
| **Tools** | Spring camera, handheld shake, post processing (DOF/vignette/chromatic/grain/color grading), blender export |

## Cameras Tab

This is where you manage all your cameras. Each camera can be set to a different mode independently:

* **Chase**: GoPro style camera that follows the car with spring physics
* **Helicopter**: Aerial follow cam for tracking shots from above
* **Game**: Uses AC's native cameras (F6 orbital, F3 track TV)
* **Anchor**: TV broadcast cameras at fixed positions around the track
* **Mirror**: Passthrough mode for NeckFX, ChaseCam, or Mirror sub modes

Every camera stores its own configuration: FOV, mode, position offsets, rotation, lens settings, shake intensity, and spring parameters. Switching one camera to helicopter mode does not affect the others. Settings auto save every 30 seconds plus on app unload.

Per camera sub settings let you fine tune ChaseCam spring behavior, NeckFX head movement parameters, and Helicopter altitude/distance separately. Presets can be saved and loaded per car.

## Anchors Tab

Place, edit, and delete TV broadcast camera positions around the track. Each anchor has waypoints that define its coverage zone. Import and export anchor layouts to share with others or reuse across sessions.

Full details on the [Anchor System](Anchor-System) page.

## Debug Tab

Toggle debug visualization overlays. When enabled, you can see anchor zones, waypoint paths, OBB bounding boxes, and camera frustums rendered directly in the 3D view. Useful for verifying anchor placement and troubleshooting coverage gaps.

## Performance Tab

* **Stats display**: Real time FPS and CPU usage monitoring
* **Quick quality presets**: One click switch between Performance, Balanced, and Quality profiles
* **Render feature toggles**: Enable or disable transparent objects, particles, sky rendering, shadows, and lighting per camera
* **LOD override**: Force LOD levels with adjustable multipliers to reduce geometry complexity
* **Draw distance and visibility**: Control how far objects render and when they fade out
* **Graphics override**: VAO toggle, track detail level, exposure compensation

## Settings Tab

* **Keyboard hotkeys**: Bind any key to camera actions, mode switches, and quick controls
* **Gamepad buttons**: Map gamepad inputs to camera functions
* **Player cycling**: Automatically switch between players on track. Configure AFK detection timeout, filter out traffic/AI cars, set cycling interval

## Monitor Tab

Output a camera feed to an external monitor without OBS capturing the game window. Connects via OBS WebSocket to a companion app. Features auto setup for windowed and fullscreen modes, monitor selection for multi display setups, and source selection to pick which camera feed goes to which display.

## Direct Tab

Launch a direct mirror window that shows a camera feed without needing OBS at all. Pick which camera to display, choose from resolution presets, and set an FPS limit. Useful for a quick second view or for setups where OBS is not available.

## Remote Tab

Connect an Android device as a wireless remote control. The phone connects via WebSocket and syncs with the app in real time. The joystick input from the phone is displayed on screen so you can see what the remote operator is doing.

## Tools Tab

* **Spring camera**: Adjust frequency, damping, and response sliders to control how the camera follows the car. See [Spring Camera](Spring-Camera) for the math
* **Handheld shake**: Master intensity slider plus individual weights for all 5 frequency layers. See [Handheld Shake](Handheld-Shake)
* **Post processing**: DOF, vignette, chromatic aberration, film grain, and full color grading per camera. See [Post Processing](Post-Processing)
* **Blender export**: Export camera data for use in Blender

## Installation

1. Copy the app folder to your Assetto Corsa lua apps directory
2. In Content Manager, enable the app under CSP apps
3. In CSP settings, enable OBS Integration under Small Tweaks
4. In OBS, add a Game Capture source pointing to Assetto Corsa

## Key Features

* Up to 4 independent camera streams to OBS
* Per camera mode selection (chase, helicopter, game, anchor, mirror)
* Per camera settings with auto persistence
* Per car preset saving and loading
* GeometryShot rendering with YEBIS AA and HDR
* TV camera anchor system with waypoint placement
* Spring physics camera movement
* Handheld shake simulation
* Post processing effects per camera
* Direct mirror window without OBS
* External monitor output
* Android remote control
* Player auto cycling with AFK detection
