# Dolly System

Cinematic keyframe camera system in the Walking Mod. Place keyframes in 3D space, connect them with smooth Catmull Rom splines, and play back as a camera track.

## Modes

**Edit mode**: Place and adjust keyframes. Move them around, change FOV at each point, adjust timing. Visual gizmos show the path and keyframe positions.

**Preview mode**: Scrub through the path manually to check framing. The camera follows the spline and you can see exactly what each section will look like.

**Playback mode**: The camera moves through the entire path automatically at the configured speed. Use this for recording.

## Controls

* **K**: Place a keyframe at the current camera position
* **P**: Toggle preview mode (scrub through path)
* **R**: Toggle playback (automatic movement along path)

## Catmull Rom Splines

Keyframes are connected using Catmull Rom interpolation. Unlike linear interpolation (which gives sharp corners) or Bezier (which needs manual tangent handles), Catmull Rom automatically creates smooth curves that pass through every keyframe. The curve at each point is influenced by the neighboring keyframes, so you get natural looking paths without tweaking tangents.

## Rig Visuals

Toggle "Rig Visuals" in the Dolly tab to see Blender style 3D gizmos overlaid on the scene:

* Orange circle gizmos at each keyframe position
* Orange arrow widgets showing movement axes
* Camera frustum wireframe (pyramid shape) at selected keyframe
* Dotted lines connecting keyframes showing the path
* Blue circle gizmos for target/focus points
* Crane arm: vertical bar from ground pivot to camera position

Gizmo size scales with distance from camera so they stay readable at any zoom level. Colors match Blender's orange/blue scheme so users who build paths in Blender see the same visual language in game.

Implementation extends `Dolly.render3D()` in `modulos/dolly.lua` using AC's `render.debugLine`, `render.circle`, and `render.debugArrow`.

## Save/Load

Dolly tracks save as JSON files. Each track stores the keyframe positions, orientations, FOV values, and timing. You can save multiple tracks and load them later. Tracks can also be created in Blender and exported via the Blender pipeline exporter.
