# OBS Chase Cam Changelog

## v5.6 (March 2026)

### Post Processing Pipeline
* Per camera GPU shader effects with zero CPU overhead
* Depth of Field with adjustable strength
* Vignette with strength control
* Chromatic Aberration (RGB channel split at edges)
* Film Grain (time based noise overlay)
* Color Grading: contrast, saturation, brightness, temperature (cool/warm)

### Camera Physics
* Spring Camera smoothing with direct frequency, damping and response sliders
* Handheld Shake with 5 layer multi frequency system and per layer weight controls

### Blender Integration
* Track surface mesh export via raycasts (works with encrypted KN5)
* Scene exporter: cameras, anchors, track spline and surface mesh to JSON
* "Export and Open Blender" one click button
* Blender importer creates cameras, anchor curves, track surface with dark asphalt material

### GeometryShot Improvements
* Per camera exposure override
* Per camera grass toggle
* Alternative shadow sets support

### UX Improvements
* Anchor auto set: enabling TV Cameras now auto switches active cameras to anchor mode
* State cleanup: spring and shake state cleared when camera deactivated
* All post processing and spring and shake settings saved per camera in config

### Tools Tab
* Centralized UI for spring camera, handheld shake, post processing and Blender export

## v5.5 (December 2025)

### Core
* Multi camera OBS integration with per camera GeometryShot rendering
* YEBIS antialiasing with CMAA and HDR texture support
* OBS texture registration via utils/obs library
* Alpha corruption fix via setOpaqueAlphaFix

### Camera Modes
* Chase: GoPro style following camera with shake and vibration
* Helicopter: aerial follow with configurable altitude and smoothing
* Game: native AC cameras (F6, F3 track cameras)
* Anchor: TV camera mode with automatic zone activation
* Mirror: passthrough NeckFX (cockpit) or ChaseCam (chase) with per camera settings

### Anchor System (TV Cams)
* Zone and rail camera modes
* OBB detection with waypoint placement
* Human error simulation on tracking cameras
* Shake effect for static cameras
* Spline based and radius based activation
* Auto activation with transition delay
* Per track anchor presets

### Performance
* Per camera world detail level
* Transparent pass toggle
* Particle and sky toggles
* Simplified shader option
* Per camera FPS limit
* Clipping plane control

### Direct Mirror
* Shared texture window for OBS capture without game capture
* GeometryShot based rendering independent of main viewport

### Remote Control
* Mobile app integration via WebSocket
* Gamepad FX support through CSP
* Parameter synchronization

### Player Cycling
* Auto switch between players on online servers
* AFK detection and skip
* Traffic car filtering
