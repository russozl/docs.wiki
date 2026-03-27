# Realistic Walking Camera v2.1

First person walking camera for Assetto Corsa. Get out of the car and walk around the track with realistic head bob, body sway, and breathing motion. Built as a CSP Lua app.

**Repo**: russozl/realistic-walking-mod (private)

## Core Features

* **Head bob and body sway**: Natural walking motion with separate vertical bob and lateral sway cycles
* **Breathing**: Camera moves slightly even when standing still (CameraMotion.sample() runs outside the movement block)
* **Phone Camera mode**: Spring damper based camera input using Second Order Dynamics. 3 presets for different phone feels.
* **Aim Friction**: Friction based aim that slows camera rotation near cars. No snapping, just resistance.
* **Dolly System**: Cinematic keyframe camera with Catmull Rom splines. Edit, preview, and playback modes.
* **Free Camera (F7)**: Unlocked camera during emotes via `ac.setCurrentCamera(ac.CameraMode.Free)`
* **25 emotes**: 10 dances, 13 gestures, 2 car animations. Per emote speed synced with Blender source.
* **Multiplayer sync**: Walk position and emotes visible to other players

## Controls

Standard WASD movement with mouse look. Hold shift to run. Emotes bound to number keys and radial menu. F7 for free camera during emotes. K/P/R for dolly system (keyframe/preview/record).

## Installation

1. Copy `Realistic Walking Camera` folder to `assettocorsa/apps/lua/`
2. Enable the app in Content Manager
3. Requires CSP v0.1.80 preview 348 or newer

## Architecture

Single app folder at `assettocorsa/apps/lua/Realistic Walking Camera/`. Modular structure with separate lua files for each system: mouse input, camera motion, dolly, phone camera, aim friction. Main loop coordinates everything.

## Tabs

* **Camera**: FOV, head bob intensity, sway settings
* **Extra (FPS)**: Performance settings (renamed from Performance in v2.1)
* **Dolly**: Keyframe editing, playback controls, rig visuals toggle
* **Phone**: Spring presets, f/z/r parameters
