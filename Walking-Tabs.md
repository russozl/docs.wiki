# Walking Mod Tabs

Complete reference for every tab in the Realistic Walking Camera app.

## Movement

Controls how the character moves through the world.

* **Walk speed**: Base walking speed
* **Run multiplier**: How much faster running is compared to walking
* **Crouch speed**: Movement speed while crouching
* **Crouch height**: How low the camera drops when crouching
* **Deep crouch**: Even lower crouch position for hiding behind objects
* **Mouse sensitivity**: How fast the camera rotates with mouse input
* **Momentum**: How much the character carries forward motion after releasing keys. Higher values make movement feel heavier
* **Direction change smoothing**: Blends between old and new movement directions so turning feels gradual instead of instant
* **Fatigue system**: Simulates getting tired from running
    * Rate: How fast fatigue builds up
    * Recovery: How fast you recover when not sprinting
    * Max reduction: Maximum speed penalty when fully fatigued
    * Sprint penalty: Extra fatigue cost for sprinting
    * Wobble: Camera wobble amount when fatigued
* **Car collision**: Prevents walking through cars
    * Radius: Collision detection distance from car surface
    * Knockback: How hard the character bounces off on contact

## Mouse

Controls mouse input processing and camera feel.

* **Hide cursor**: Automatically hides the mouse cursor while walking
* **Smoothing**: Filters mouse input to reduce jitter. Higher values feel smoother but add input lag
* **Tilt on fast movement**: Camera tilts slightly when moving the mouse quickly, simulating head tilt during fast looks
* **Path intention filter**: Predicts where you are trying to look and smooths the path toward it
* **Phone camera**: Spring damper system that makes camera movement feel like holding a phone
    * f (frequency): How responsive the spring is. Lower values feel heavier
    * z (damping): Controls overshoot. Values below 1 bounce, above 1 feel sluggish
    * r (response): Initial snap speed on new input
* **Handheld shake**: Adds subtle camera shake that simulates hand held filming

## Camera Effects

Visual effects that make the camera feel alive and human.

* **Head bob**: Rhythmic vertical and lateral movement synced to footsteps
    * Frequency: Bob cycle speed, tied to walk speed
    * Amount: How much the camera bobs vertically
    * Sway: Side to side movement during walking
    * Bounce: Extra vertical impact on each footstep
* **Natural sway**: Organic slow camera drift that happens even when standing still
    * Pitch/yaw/roll: Which axes receive sway
    * Octaves: Layers of noise combined for organic feel
    * Persistence: How much each octave contributes relative to the previous one
* **Look velocity sway**: Camera tilts in the direction you are looking when turning quickly
* **Breathing/idle sway**: Simulates chest breathing and subtle body motion when idle
    * Speed: Breathing rate
    * Intensity: Overall breathing amplitude
    * Nod: Slight head nod with each breath
    * Lean: Side to side lean from weight shifting
    * Turn: Subtle head rotation from neck movement
    * Chest rise: Vertical movement from chest expansion

## View and FOV

Controls the camera field of view and eye position.

* **Eye height**: Vertical position of the camera relative to ground level
* **FOV range**: Minimum and maximum field of view values
* **Zoom per scroll step**: How much the FOV changes with each mouse scroll tick
* **Gamepad zoom**: FOV control mapped to gamepad triggers or sticks
* **Discrete zoom**: Snaps to fixed FOV values instead of smooth scrolling

## Blur and DOF

Depth and motion blur effects.

* **Depth of field**: Blurs objects based on distance from the focus point. Adjustable focus distance and blur intensity
* **Motion blur**: Blurs the image based on camera movement speed. Creates a cinematic look during fast pans and turns

## Aimbot

Automatic tracking system for locking the camera onto subjects.

* **Lock on system**: Point near a car or object to lock the camera onto it. The camera smoothly tracks the target as it moves
* **Aim smoothing**: How gradually the camera moves toward the locked target. Lower values snap faster, higher values give a smoother cinematic pan

## Stickman

Controls the visible character model while walking.

* **Character model visibility**: Show or hide the walking character
* **Rendering options**: Toggle shadow casting, transparency, and rendering quality for the character model

## Dolly

Cinematic keyframe camera system for creating smooth camera paths.

* **Keyframe system**: Place camera positions and the system interpolates between them using Catmull Rom splines
* **Crane controls**: Simulate crane arm movement with adjustable height and reach
* **Movement speed**: Playback speed for the dolly path. Can be adjusted per segment

See [Dolly System](Dolly-System) for full details.

## Recorder

Record and replay walking paths.

* **Record/playback**: Start recording your walking path, then play it back to recreate the exact same movement
* **Keyframe recording**: Records position and rotation at each frame for precise reproduction
* **Export**: Save recorded paths to share or reuse later

## Gamepad

Full gamepad support configuration.

* **Stick sensitivity**: How fast the camera rotates and character moves with analog sticks
* **Trigger settings**: Configure trigger deadzones and response curves
* **Button mapping**: Remap all gamepad buttons to different actions

## Phone Gyro

Placeholder tab for future phone gyroscope input. Currently disabled.

## Flashlight

Portable light source for dark tracks and night sessions.

* **Brightness**: Light intensity
* **Cone angle**: How wide the light beam spreads
* **Range**: How far the light reaches
* **Flash styles**: Switch between different light behaviors
    * Normal: Steady constant light
    * Strobe: Rapid on/off flashing
    * SOS: Morse code SOS pattern

## Tracking

Head and body tracking for camera control.

* **Head/body tracking options**: Select which tracking input drives the camera
* **Smoothing**: Filter tracking data to reduce jitter
* **Prediction**: Anticipate head movement to reduce perceived latency

## Driver

Camera settings for when you are inside the car.

* **Driver view camera offset**: Adjust the camera position relative to the default driver eye point
* **Head rotation limits**: Maximum angles the head can rotate left/right and up/down while in the driver seat

## Character

Choose and customize the walking character model.

* **Model selection**: Pick from available character models (CJ, Paul Walker, Cheems, Mixamo characters)
* **Body customization**: Adjust proportions and appearance of the selected model

## Race Start

Camera behavior during race start sequences.

* **Race start camera position**: Where the camera sits during the countdown and grid formation
* **Transition timing**: How quickly the camera moves from the race start position to normal walking view after the race begins

## Keybinds

Full keyboard binding interface for every action in the mod.

* Bind any key to any walking action
* Supports modifier keys (shift, ctrl, alt)
* Reset individual bindings or all bindings to defaults

## Anim Debug

Developer tool for inspecting animations. Only useful for development.

* **Animation state display**: Shows which animation is currently playing, blend weights, and transition states
* **Skeletal visualization**: Renders the character skeleton as lines so you can see bone positions and rotations in real time

## Motion

Advanced motion system settings.

* **Full body IK**: Inverse kinematics that plants feet on the ground and adjusts the body pose to match terrain. Prevents feet from floating or clipping through slopes
* **Motion capture simulation**: Settings that control how the procedural motion system generates realistic body movement during walking, running, and idle states
