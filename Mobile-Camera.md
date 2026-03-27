# Mobile Camera v1.7.2

Simulation of a cellphone camera mounted on the car or held by hand. Physics driven by real G forces, angular velocity and jerk detection. Every movement of the car affects how the camera behaves, from breathing patterns to hand tremor under heavy braking.

## Camera Behavior

The camera simulates a person holding a phone inside or near a car. It responds to:

* G forces pushing the hand around
* Jerk (rate of change of acceleration) causing micro wrist corrections
* Breathing expanding the chest and moving the camera
* Hand grip weakening under sustained forces
* Arm spring physics with damping and mass

The result is a camera that feels alive without any procedural animation. Everything is physics driven.

## Main Systems

### Hand Physics
The hand has grip strength that varies over time. Under high G forces the grip weakens, causing more camera movement. Fatigue builds up during sustained forces and recovers when the car is stable. Breathing adds a subtle rhythmic motion even when stationary.

Parameters: grip strength, stiffness, damping, reaction delay, surprise multiplier, fatigue rate, tremor amplitude.

### Arm Physics
The arm acts as a spring connecting the phone to the body. It has independent spring forces for each axis (X/Y/Z) with damping and max displacement limits. The arm transitions between inside car and outside car positions.

### G Force Response
G forces from the car affect the camera through multiple channels: pitch response, roll response, yaw response. Each can be tuned independently. A G force amplification system scales instability based on how hard the car is cornering or braking.

### Body and Camera Separation
At extreme G forces (above 2.5G by default) the camera separates from body movement. The body follows the car while the camera lags behind, creating a natural disconnected feel during aggressive driving.

### Arc Zone System
The camera has three zones around the car: frontal, lateral and rear. Each zone has its own position offsets, arm distances and pitch limits. Moving between zones blends smoothly. There is yaw resistance with non linear curves to simulate the difficulty of looking behind.

## Tracking

Humanized car tracking with reaction delay, overshoot, micro corrections, prediction error and drift. The tracking system simulates a real person trying to follow a car with a phone. It includes shoulder limits that break and restore as the car moves around.

Smart tracking adjusts tracking speed and accuracy based on the car's behavior.

## Zoom

Progressive zoom that changes FOV based on speed. Can be configured with min/max FOV, zoom speed and interpolation. Supports both smooth progressive zoom and jump steps for quick changes.

## Sway and Shake

Two sway systems run independently:
* Idle sway adds gentle movement when the car is stationary
* Continuous sway adds slow drift during driving

Phone shake applies high frequency noise filtered to feel natural. Camera inertia adds momentum to all movements.

## Variable Center

The camera center point drifts slowly over time, simulating how a person naturally shifts their grip. Configurable drift amount, speed and change interval.

## Motion System

Ported from the Walking Mod. Adds procedural motion layers: breathing with configurable frequency, natural pitch/roll/yaw movement, handheld shake and focus drift. All speed dependent.

## Controls

Movement: WASD, Q/E (roll), R/F (vertical), H (reset)

Mouse look available with configurable sensitivity, activation key and axis inversion. Supports free look and arc horizontal modes.

Full gamepad support with configurable sensitivity, response curves, deadzones and axis mapping. Triggers can control vertical movement. Shoulder buttons control roll. D pad controls zoom.

## Presets

Per car auto save and load. Presets stored as INI files in the presets folder. Export and import between setups. Auto saves every 30 seconds. Over 160 settings serialized per preset.

## Cinematic Mode

Toggles to disable virtual mirror, extra HUD and neck FX for clean recording output.

## UI Tabs

Tips, Camera Position, G Force Response, Hand vs G, Tracking, Breathing, Body/Camera Separation, Arc Zones, Wrist Physics, Sway, Shake, Inertia, Variable Center, Motion, Mouse Control, Gamepad, Zoom, Car Selection, Cinematic, Presets, Keybinds, Roll Control, Follow Car, Walking Mode.
