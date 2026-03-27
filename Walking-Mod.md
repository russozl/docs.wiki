# Realistic Walking Camera v2.1

First person walking camera for Assetto Corsa with advanced movement physics, multiplayer sync, cinematic tools and 25 emotes. Walk around tracks, enter and exit cars, dance with other players, record cinematic paths.

## Main Features

* Physics based head bob that scales with movement speed
* 6 gimbal stabilization modes (Pan Follow, Lock, FPV, Pan+Tilt, Vortex)
* Phone camera with spring damper physics
* Dolly system for cinematic keyframe paths with Catmull Rom splines
* 25 emote animations with synced multiplayer dancing
* Third person mode with collision detection
* Multiplayer position sync (see other players walking)
* Aimbot lock on system for tracking subjects
* Depth of Field with autofocus
* Flashlight with multiple styles
* 4 avatar models (CJ, Paul Walker, Cheems, Mixamo)
* Path recorder for saving and replaying walking routes
* Race referee integration with AssettoServer
* Custom camera motions (JSON based, user creatable)
* Custom character support with Mixamo pipeline
* Blender export pipeline for both camera motions and dolly paths

## Movement

WASD to move, Shift to run, Ctrl to crouch. The character has inertia and momentum so movement feels weighted. A fatigue system affects running speed over time. Direction changes cause subtle camera shaking. Path deviation simulates realistic off path wobbling.

Deep crouch available with Ctrl+Z for a separate lower position.

## Camera Motion System

The camera uses JSON motion files for handheld shake that overlays on top of your camera. Each motion file defines per frame offsets for position (X, Y, Z) and rotation (pitch, yaw, roll). Motions loop automatically and the mod switches between walk and run type motions based on your speed.

Bundled motions include "Walk to the Store" (casual phone sway, ~19 seconds) and "Handycam Run" (aggressive running shake). You can create your own by writing JSON files or exporting camera animations from Blender.

Motion intensity is adjustable with the Scale sliders in the Motion tab. Motions play at 50% speed when idle, giving a subtle breathing effect even when standing still.

### Creating Custom Motions

Create a JSON file with this structure:

```json
{
    "name": "My Motion",
    "fps": 24,
    "loop": true,
    "type": "walk",
    "frames": [
        {"ox": 0.0, "oy": 0.0, "oz": 0.0, "pitch": 0.0, "yaw": 0.0, "roll": 0.0}
    ]
}
```

| Field | What it does | Values |
|-------|-------------|--------|
| name | Shows in the UI dropdown | Any text |
| fps | How fast frames play | 24 or 30 |
| loop | Repeat forever | true or false |
| type | Auto selection | "walk" or "run" |

Frame offset ranges: position -0.15 to 0.15 meters, rotation -5 to 5 degrees. Start small.

Drop the JSON file in the motions folder and hit Reload Motions in game.

## Custom Characters

You can add your own 3D character models. The pipeline is:

1. Get a humanoid FBX from Mixamo or elsewhere
2. Rename bones in Blender to match the `DRIVER:RIG_*` naming convention
3. Convert to KN5 using KS Editor
4. Place the KN5 in the avatars folder
5. Register in the AvatarModels config

Characters need these bones: Hips, Spine, Spine1, Spine2, Neck, Head, LeftUpLeg, LeftLeg, LeftFoot, RightUpLeg, RightLeg, RightFoot, LeftArm, LeftForeArm, RightArm, RightForeArm (all prefixed with `DRIVER:RIG_`).

Custom animations follow the same bone naming. Download from Mixamo at 60fps with skin, retarget in Blender, export as KSANIM via KS Editor.

## Blender Export Pipeline

Two export modes using the provided Blender script:

**Camera motions**: Export camera keyframes as relative offsets. Animate your camera with subtle movement in Blender (0.01 to 0.1 meters, 1 to 3 degrees), run the export script, and the JSON motion file is ready to drop in the motions folder.

**Dolly paths**: Export camera keyframes as absolute world positions. Set up a camera path in Blender and export as a dolly track. The script handles the Blender to AC coordinate conversion (Y up becomes Z forward, negated).

For a cinematic workflow: build reference scenes in Blender matching the AC track layout, animate cameras, export as dolly paths, and replay in game.

## Controls

Movement: WASD, Shift (run), Ctrl (crouch), Space (jump, disabled by default)
Camera: Mouse look, Q/E (roll), R/F (height)
Gimbal: Z+WASD (pitch/yaw), C+WASD (orbit/dolly/crane), V (reset)
Emotes: Keys 2 through 8
Dolly: K (add keyframe), Shift+K (remove), P (play/pause), R (reset)
DOF: L (toggle), M (mode), arrows (focus distance)
Motion: F5 (cycle motions), Reload Motions button in UI
Misc: B (aimbot lock), T (third person), H (reset to car), TAB (cinematic mode)
