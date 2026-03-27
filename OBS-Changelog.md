# OBS Chase Cam Changelog

## v5.5

* Fixed car flickering at high speeds (rendering pipeline rewrite)
* Fixed NeckFX flickering in mirror mode
* Fixed game camera overlay/ghosting with `setOpaqueAlphaFix(true)`
* Per camera independence: all settings stored per camera, not globally
* Settings persistence: global auto save every 30 seconds plus per car presets on the same timer and on app unload
* `APP_ACTIVE` saved and loaded per camera in preset files
* Ported TV cams anchor system from `russozl_tv_cams` into the app
* Added "TV Cams" as selectable camera mode (anchor) with per camera opt in
* Removed Gamepad tab from main tabs

## v5.6

* **Post Processing**: Per camera GPU shader effects. DOF, vignette, chromatic aberration, film grain, color grading (contrast, saturation, brightness, temperature). All in the Tools tab. Zero CPU overhead since everything runs as GPU shader passes on the GeometryShot.
* **Spring Camera**: Second Order Dynamics spring system for camera movement. Configurable frequency, damping, and response parameters. Smoother, more physical camera behavior.
* **Handheld Shake**: Multi layer shake simulation. 5 frequency layers from body sway to finger micro tremor. Phase offsets and harmonics to avoid repetitive patterns. Intensity slider with per layer weights.
* **Blender Integration**: Scene exporter captures cameras, anchors, and track surface mesh. Blender importer creates matching 3D scene. Exporter.py converts Blender edits back to AC formats. "Export and Open Blender" button for one click workflow.
* **Track Surface Mesh**: Raycast based track geometry export. Fires a grid of rays to approximate the road surface for use in Blender as ground reference.
* **UX Improvements**: Cleaner tab layout, better slider responsiveness, improved preset management UI.
* **Config Save/Load**: Manual save and load from UI in addition to auto save. Per track anchor presets auto load on track change.
