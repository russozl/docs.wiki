# Mobile Camera

Cellphone camera simulation for Assetto Corsa. Simulates holding a phone inside or near a car with G force physics, hand shake, and tracking behavior. Single file CSP Lua app.

## Camera Modes

**Helmet mode**: Phone mounted near the driver head. Reacts to G forces as if someone is holding their phone up while wearing a helmet. Tighter movement range, more stable.

**Handheld mode**: Phone held freely by hand. More movement, more shake, bigger reactions to bumps and acceleration. Feels like a passenger filming from the seat.

**Cinematic mode**: Stabilized phone with virtual mirror disabled. Smoother movement for cleaner footage.

## Tabs

| Tab | What it does |
|-----|-------------|
| **Tips** | Quick start guide, feature overview |
| **Camera Position** | Horizontal/vertical/forward offsets, preset positions |
| **G-Force** | G-force intensity, direction sensitivity |
| **Physics** | Suspension stiffness, damper, weight transfer |
| **Hand vs G** | Hand movement override, sensitivity multiplier, blend priority |
| **Inertia and Shake** | Inertia weight, spring frequency, damping, shake/vibration intensity |
| **Mouse Control** | Sensitivity, acceleration, deadzone, invert axes |
| **Sway Systems** | Body sway frequency/amplitude/damping, rotation lean |
| **Motion (WM)** | Walking Mod integration, head bob sync, footstep sync |
| **Gamepad** | Sensitivity, acceleration, deadzone, trigger sensitivity, button remapping |
| **Tracking** | Tracking mode, smoothing, prediction, filter strength |
| **Keybinds** | Key binding interface, reset defaults |
| **Beta VR Control** | VR headset input, controller mapping (beta) |

## Tips Tab

Quick start guide for new users. Covers the basic workflow: pick a camera mode, adjust position, tune the physics to your liking. Highlights the most important features and points you to the right tabs for common adjustments.

## Camera Position Tab

Control where the virtual phone sits relative to the car.

* **Horizontal offset**: Shift the camera left or right from center
* **Vertical offset**: Raise or lower the camera height
* **Forward offset**: Move the camera forward or backward in the car
* **Preset positions**: One click presets for common positions like driver POV, passenger POV, and rear seat

## G-Force Tab

How the camera reacts to the car acceleration forces.

* **G-force intensity**: Master strength of all G force reactions. Higher values make the camera move more under acceleration
* **Direction sensitivity**: Control how much the camera responds to lateral (cornering) versus longitudinal (braking/acceleration) forces separately
* **Lateral sensitivity**: Fine tune sideways G force response independently
* **Longitudinal sensitivity**: Fine tune forward/backward G force response independently

## Physics Tab

Physical simulation parameters that control how the camera behaves mechanically.

* **Suspension stiffness**: How rigidly the camera is held in position. Higher values resist movement, lower values let it float more freely
* **Damper**: How quickly oscillations settle down after a bump or force change. Higher damping stops bouncing faster
* **Weight transfer**: How much the camera shifts position under sustained G forces, simulating the phone being pulled by inertia

## Hand vs G Tab

Balance between hand held movement and G force physics.

* **Hand movement override**: How much direct hand motion (mouse/gamepad input) overrides the physics simulation
* **Sensitivity multiplier**: Scale the hand input sensitivity up or down
* **Blend priority**: When both hand input and G forces are active, this controls which one dominates the final camera position

## Inertia and Shake Tab

Fine tune the mechanical feel of holding the phone.

* **Inertia weight**: How heavy the phone feels. Higher values make it resist movement changes and settle slower
* **Spring frequency**: Natural oscillation frequency of the camera spring system
* **Damping**: How quickly the spring oscillation dies out
* **Shake intensity**: Amount of random hand shake noise added to the camera
* **Vibration intensity**: High frequency vibration from the car engine and road surface

## Mouse Control Tab

Configure mouse input for direct camera control.

* **Sensitivity**: How fast the camera moves per mouse movement
* **Acceleration**: Extra speed added when moving the mouse quickly
* **Deadzone**: Minimum mouse movement before the camera starts responding
* **Invert axes**: Flip horizontal or vertical mouse input direction

## Sway Systems Tab

Organic low frequency camera movement that adds life to the footage.

* **Body sway frequency**: How fast the slow swaying motion cycles
* **Body sway amplitude**: How far the camera sways from center
* **Body sway damping**: How quickly sway settles after disruption
* **Rotation lean**: Camera tilts into turns and sway direction for a natural handheld look

## Motion (WM) Tab

Integration with the Walking Mod when both apps are running together.

* **Walking Mod integration**: Enable or disable sync with the Walking Mod movement system
* **Head bob sync**: Match the mobile camera bob to the walking footstep cycle
* **Footstep sync**: Time camera impacts to walking footstep events

## Gamepad Tab

Full gamepad configuration.

* **Sensitivity**: Camera rotation speed with analog sticks
* **Acceleration**: Extra speed on full stick deflection
* **Deadzone**: Stick movement threshold before camera responds
* **Trigger sensitivity**: How triggers affect camera functions
* **Button remapping**: Reassign gamepad buttons to different actions

## Tracking Tab

Automatic camera tracking configuration.

* **Tracking mode**: Select what the camera tracks (nearest car, specific car, manual target)
* **Smoothing**: Filter strength for tracking movement. Higher values give smoother but slower tracking
* **Prediction**: Anticipate target movement to reduce tracking lag
* **Filter strength**: Overall aggressiveness of the tracking filter

## Keybinds Tab

Keyboard shortcut configuration.

* **Key binding interface**: Click a function, then press a key to bind it
* **Reset defaults**: Restore all keybinds to their original assignments

## Beta VR Control Tab

Experimental VR headset input support. This feature is in beta.

* **VR headset input**: Use head rotation from a VR headset to control the camera direction
* **Controller mapping**: Map VR controller buttons and triggers to camera functions

## G Force Physics

The camera reacts to the car acceleration forces in real time. Hard braking tilts the phone forward. Cornering shifts it laterally. Bumps and curbs create vertical jolts. The response is physical, driven by the car actual telemetry data rather than scripted animations.

## Jerk Response

Beyond G forces, the system also responds to the rate of change of acceleration (jerk). Sudden impacts like hitting a curb or tapping the brakes create sharp camera movements that settle quickly. This is what makes it feel like a phone in a hand rather than a smoothly mounted camera.

## Real Mirrors

For Free Camera mode, the app tells CSP which car is focused so that real mirrors render correctly. Called on activation and on car switch.
