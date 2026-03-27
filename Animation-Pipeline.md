# Animation Pipeline

Mixamo to Blender to ksanim. Full pipeline for getting custom character animations into Assetto Corsa's Walking Mod. Guide version 4.

## Pipeline Steps

1. **Nuclear cleanup in Blender**: Start with 0 objects, 0 actions. Clean slate.

2. **Add Light + Camera**: Basic scene setup.

3. **Import CJ FBX**: Import the AC character model. Rename bones from `:` to `_` separators BEFORE retargeting. This is critical because the retarget script expects underscore naming.

4. **Remove empties**: Clean up empty objects left from the FBX import.

5. **Import Mixamo FBX**: Import the animation you downloaded from Mixamo.

6. **Retarget**: World space delta retarget with 51 mapped bones plus 2 propagated bones. The script calculates the transform difference between source and target bone in world space and applies it.

7. **Root motion handling**:
   * Idle animations: Zero ALL root motion (character stays in place)
   * Emotes: Keep XYZ in bones (natural body movement)
   * Walk/run: Zero X/Z, keep Y (vertical bob preserved, forward motion handled by game)

8. **IK pass**:
   * Foot IK: Adjusts root Y frame by frame to keep the lowest foot on the ground (max 1.5cm deviation). Required for all animations.
   * Body IK: Uses feet + hands + head as reference points. Needed for breakdance and inversions.

9. **Delete Mixamo armature**: Remove the source skeleton, keep only the retargeted CJ.

10. **Export ksanim**: Custom binary writer that reads pose matrices directly from Blender. NOT the standard ksanim plugin.

## Why Custom Exporter

The standard ksanim Blender plugin applies negative bone corrections (negabones) during export. When combined with the world space delta retarget, this double corrects the transforms and produces wrong results. The custom exporter writes raw pose matrices from Blender without any additional correction.

## Foot IK

For each frame, find the foot that's lowest (closest to ground). Adjust the root bone Y position so that foot sits on the ground plane. Cap the adjustment at 1.5cm to avoid jittery corrections. This prevents floating feet and ground clipping.

## Body IK

For complex animations like breakdance where hands touch the ground and the body inverts, Foot IK alone isn't enough. Body IK uses five reference points (both feet, both hands, head) to keep the character grounded through the whole animation.

## Current Library

25 animations exported: 10 dances, 13 gestures, 2 car animations. Each has per emote speed calculated as `1/(frames/60fps)` and synced with the Blender source timing.

## Files

* Guide: `C:\Users\sergio\Downloads\animations\guides\EXPORT_GUIA_v4.md`
* Retarget script: `C:\Users\sergio\Downloads\animations\retarget\pipeline_v4.py`
* KN5 writer: `C:\Users\sergio\Downloads\animations\retarget\kn5_v6_writer.py`
