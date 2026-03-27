# Blender Pipeline

Round trip workflow between Assetto Corsa and Blender. Export your AC scene to Blender, edit camera paths and anchors visually, then export back to AC.

## AC to Blender (Scene Export)

The scene exporter captures your current setup from inside AC:

* Camera positions and orientations for each camera
* Anchor positions and waypoints from the TV cam system
* Track surface mesh generated via raycasts (a grid of rays fired downward to approximate the road surface)

The track surface mesh isn't the actual track model. It's a raycast approximation that gives you enough geometry in Blender to see where the road is, place cameras at correct heights, and preview shots with proper ground reference.

## Blender Import

The Blender importer script reads the exported data and creates:

* Camera objects at each exported position with matching FOV and orientation
* Anchor markers at each TV cam position with waypoint paths
* Track surface mesh from the raycast data

You get a 3D scene in Blender that roughly matches what you see in AC. From there you can adjust camera positions, create new dolly paths, or rearrange anchors with Blender's full 3D editing tools.

## Blender to AC (Export)

`Exporter.py` handles the conversion back to AC formats:

* **Dolly tracks**: Camera keyframe paths exported as dolly JSON for the Walking Mod dolly system
* **Motion data**: Camera animation exported as motion JSON
* **Anchor layouts**: Anchor positions and waypoints exported in the anchor system format

## Export and Open Blender

The "Export and Open Blender" button in the AC app does everything in one click. It exports the current scene data, writes the files, and launches Blender with the importer script. No manual file shuffling needed.

## Blender Files

Working files live on Desktop:

* `rwc_motion_preview.blend` : Camera POV with street scene, motion keyframed
* `rwc_camera_scene.blend` : Template scene with car model
* `blender_to_walkingmod_exporter.py` : Exports camera animation to dolly JSON or motion JSON
