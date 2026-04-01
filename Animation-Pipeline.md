# Animation Pipeline

Mixamo to Blender to KSANIM. Full workflow for getting custom character animations into the Walking Mod.

## Overview

The pipeline takes any Mixamo animation (or custom FBX), retargets it to the AC character skeleton, applies IK corrections, and exports as KSANIM. The result is a clean animation that works with the Walking Mod's avatar system.

## Step by Step Workflow

### 1. Clean Blender Scene

Start with an empty Blender file. Delete all default objects. You need 0 objects and 0 actions before importing anything. This prevents naming conflicts and stale data.

### 2. Import the AC Character

Import the target character FBX (the model you want to animate in game). Immediately rename all bones from colon separators to underscore separators. This must happen before retargeting because the retarget script expects underscore naming.

### 3. Import the Mixamo Animation

Download your animation from Mixamo as FBX (60fps, With Skin, no Keyframe Reduction). Import it into the same Blender file. You now have two armatures: the AC character and the Mixamo animation source.

### 4. Retarget

Run the retarget script to map the Mixamo skeleton to the AC skeleton. The script handles bone matching and transfer automatically.

### 5. Root Motion

Different animation types need different root motion handling:

* **Idle animations**: zero ALL root motion. The character stays in place
* **Emotes**: keep XYZ in bones. Natural body movement (swaying, leaning) is preserved
* **Walk/run**: zero X and Z (horizontal), keep Y (vertical bob). Forward motion is handled by the game engine, not the animation

### 6. IK Pass

Two IK systems fix ground contact:

**Foot IK** (required for all animations): Adjusts the character so feet stay on the ground. Prevents floating feet and ground clipping.

**Body IK** (breakdance and inversions only): Keeps the character grounded through complex movements where the body inverts or hands touch the ground.

### 7. Clean Up

Delete the Mixamo source armature. Only the retargeted AC character remains.

### 8. Export KSANIM

Export using the custom KSANIM exporter included in the pipeline. Do NOT use the standard KSANIM Blender plugin as it is incompatible with this retarget method.

## Animation Library

25 animations currently exported:

* 10 dance emotes (Brooklyn Uprock, Silly Dancing, Rumba, Bboy, Breakdance 1990, Breakdance Freeze, Flair, Hip Hop, Robot Hip Hop, Samba)
* 13 gesture/action emotes (Cheering, Jump, Leaning, Pointing, Waving, Salute, Death, Golf Drive, Looking, QB Pass, Shoved, Singing, Talking Phone)
* 2 vehicle animations (Enter Car, Exit Car)

Each animation plays at its original Mixamo speed.

## Tips

* Always validate bone naming before retargeting. One wrong bone name means that bone won't animate
* Test animations in game after each export. Some Mixamo animations have contact issues that only show up in AC
* For breakdance moves, always run Body IK. Foot IK alone can't handle inversions
* Keep the Blender file organized. Name your actions clearly so you can re export later without confusion
