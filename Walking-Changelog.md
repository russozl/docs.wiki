# Walking Mod Changelog

## v2.1.0 (2026-03-25)

* **Phone Camera**: Second Order Dynamics spring system added to mouse.lua. Three presets (tight, loose, cinematic) for different phone camera feels. See [Phone Camera](Phone-Camera).

* **Aim Friction**: New friction based aim that slows camera rotation when looking near cars. Configurable outer/inner radius and strength. Uses dot product check per car. See [Aim Friction](Aim-Friction).

* **Hold keybind fix**: Auto resolve now runs on the key release frame instead of continuously. Fixes issues where hold bindings would trigger repeatedly.

* **Motion fix**: `CameraMotion.sample()` moved outside the movement block. Camera now breathes even when standing still. Previously, stopping movement would freeze the breathing motion.

* **Performance tab renamed**: "Performance" tab renamed to "Extra (FPS)" for clarity.

* **GTA V references removed**: All leftover GTA V naming and references cleaned out from the codebase.

* **Custom motions fallback**: `custom_motions.txt` fallback for loading user defined motions when `io.popen` fails (some systems block pipe commands).

* **Documentation**: README.md, CHANGELOG.md, and CUSTOM-CONTENT-GUIDE.md added to the repo.

## Pending

* Dolly rig visuals (Blender style 3D gizmos in game)
* Public tutorial repo (separate from private code repo)
