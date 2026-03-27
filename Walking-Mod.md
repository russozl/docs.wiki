# Realistic Walking Camera

First person walking camera for Assetto Corsa. Get out of the car and walk around the track with realistic head bob, body sway, and breathing motion. Built as a CSP Lua app.

## Core Features

* **Head bob and body sway**: Natural walking motion with separate vertical bob and lateral sway cycles
* **Breathing**: Camera moves slightly even when standing still
* **Phone Camera mode**: Spring damper based camera input using Second Order Dynamics with presets for different phone feels
* **Aim Friction**: Friction based aim that slows camera rotation near cars without snapping
* **Dolly System**: Cinematic keyframe camera with Catmull Rom splines for edit, preview, and playback
* **Free Camera (F7)**: Unlocked camera during emotes
* **25 emotes**: 10 dances, 13 gestures, 2 car animations with per emote speed
* **Multiplayer sync**: Walk position and emotes visible to other players

## Tabs

| Tab | What it does |
|-----|-------------|
| **Movement** | Walk/run/crouch speed, momentum, fatigue system, car collision |
| **Mouse** | Cursor, smoothing, tilt, path filter, phone camera spring, handheld shake |
| **Camera Effects** | Head bob, natural sway, look velocity sway, breathing/idle sway |
| **View & FOV** | Eye height, FOV range, zoom steps, gamepad zoom |
| **Blur/DOF** | Depth of field, motion blur |
| **Aimbot** | Lock on tracking, aim smoothing |
| **Stickman** | Character model visibility, rendering options |
| **Dolly** | Cinematic keyframes, crane controls, movement speed |
| **Recorder** | Record/playback walking paths, keyframe recording, export |
| **Gamepad** | Stick sensitivity, trigger settings, button mapping |
| **Phone Gyro** | Placeholder (disabled) |
| **Flashlight** | Brightness, cone angle, range, flash styles |
| **Tracking** | Head/body tracking, smoothing, prediction |
| **Driver** | Driver view offset, head rotation limits |
| **Character** | Model selection, body customization |
| **Race Start** | Race start camera position, transition timing |
| **Keybinds** | Full keyboard binding interface |
| **Anim Debug** | Animation state display, skeletal visualization (dev only) |
| **Motion** | Full body IK, motion capture simulation |

Full tab details on the [Walking Tabs](Walking-Tabs) page.

## Controls

Standard WASD movement with mouse look. Hold shift to run. Emotes bound to number keys and radial menu. F7 for free camera during emotes. K/P/R for dolly system (keyframe/preview/record).

## Installation

1. Copy the app folder to your Assetto Corsa lua apps directory
2. Enable the app in Content Manager
3. Requires a recent CSP preview build
