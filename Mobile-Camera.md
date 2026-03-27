# Mobile Camera v1.7.2

Simulation of a cellphone camera held by hand near a car. Physics driven by real G forces, angular velocity and jerk detection. Every movement of the car affects how the camera behaves.

## Camera Behavior

The camera simulates a person holding a phone. It responds to:

* G forces pushing the hand around
* Jerk (rate of change of acceleration) causing micro wrist corrections
* Breathing expanding the chest and moving the camera
* Hand grip weakening under sustained forces
* Arm spring physics with damping and mass

Everything is physics driven. No procedural animation.

## Main Systems

### Hand Physics

The hand has grip strength that varies over time. Under high G forces the grip weakens, causing more camera movement. Fatigue builds up during sustained forces and recovers when the car is stable.

**Tuning guide:**

* Want a steady camera? Increase `grip strength` to 0.9+ and reduce `fatigue rate` to 0.1 or below
* Want a shaky amateur look? Lower `grip strength` to 0.4, raise `tremor amplitude` to 0.8
* Want realistic fatigue during endurance? Set `fatigue rate` to 0.5 and `recovery rate` to 0.2 so the camera gets wobblier over long high G sections and slowly recovers on straights
* `surprise multiplier` controls the jolt on sudden impacts (curbs, collisions). Set to 2.0+ for dramatic reactions, 0.5 for subtle
* `reaction delay` adds human latency. 0.05s is tight, 0.15s feels like someone not paying attention

### Arm Physics

The arm acts as a spring connecting the phone to the body. Independent spring forces for each axis (X/Y/Z) with damping and max displacement limits.

**Tuning guide:**

* For a rigid mount feel: increase `stiffness` on all axes to 15+ and `damping` to 0.8+
* For loose handheld: reduce `stiffness` to 3 on X/Z and 5 on Y, set `damping` to 0.3
* `max displacement` caps how far the arm stretches. Keep it under 0.3m for realism, go to 0.5m+ for exaggerated style
* The arm transitions between inside and outside car positions. Use `arm distance` to control how far the phone extends from the body

### G Force Response

G forces affect the camera through pitch, roll and yaw response channels, each tuned independently.

**Tuning guide:**

* For street driving: pitch 0.6, roll 0.4, yaw 0.3. Mild and natural
* For track/drift replays: pitch 1.0, roll 0.8, yaw 0.6. The camera reacts hard to cornering and braking
* `G force amplification` scales instability based on total G. Set the curve start at 0.5G and max at 3G for progressive buildup
* If the camera feels too calm during hard cornering, raise the `lateral multiplier`
* If braking zones look boring, raise the `longitudinal multiplier`

### Body and Camera Separation

Above a G threshold (default 2.5G), the camera separates from body movement. The body follows the car while the camera lags behind.

**Tuning guide:**

* Lower the threshold to 1.5G for earlier separation (more dramatic, good for drift)
* Raise to 3.5G for only the most extreme moments
* `camera lag speed` controls how slowly the camera catches up. 0.3 = heavy disconnect, 0.8 = subtle

### Arc Zone System

Three zones around the car: frontal, lateral and rear. Each zone has its own position offsets, arm distances and pitch limits. Moving between zones blends smoothly.

**Tuning guide:**

* `yaw resistance` controls how hard it is to look sideways/behind. Use non linear curves (exponential) to make looking backward progressively harder
* Set `frontal pitch` range to -10 to +5 degrees for natural forward filming
* Set `rear pitch` range to -5 to +15 degrees so looking back lifts the camera slightly
* `blend speed` between zones: 0.3 for smooth cinematic transitions, 0.8 for snappy response

### Tracking

Humanized car tracking with reaction delay, overshoot, micro corrections, prediction error and drift.

**Tuning guide:**

* `reaction delay`: 0.1s for attentive operator, 0.3s for casual feel
* `overshoot`: 0.2 for clean tracking, 0.6 for noticeable human error when the car changes direction
* `prediction error`: adds slight misjudgment of car trajectory. 0.1 is subtle, 0.4 makes the operator look distracted
* `drift`: slow wandering of the tracking point. 0.05 for tight, 0.2 for lazy
* Smart tracking adjusts speed and accuracy based on car behavior automatically

### Zoom

Progressive zoom that changes FOV based on speed.

**Tuning guide:**

* `min FOV` 40 to `max FOV` 80 gives a natural range
* For dramatic speed effect: min 30, max 90
* `zoom speed` 0.5 for smooth cinematic zoom, 2.0 for reactive quick zoom
* Jump steps available for quick preset changes instead of smooth interpolation

### Sway and Shake

Two independent sway systems plus phone shake:

* **Idle sway**: gentle drift when car is stationary. Amplitude 0.02, frequency 0.5 for subtle breathing feel
* **Continuous sway**: slow drift while driving. Keep amplitude under 0.05 to avoid nausea
* **Phone shake**: high frequency noise. Intensity 0.3 for subtle, 0.8 for shaky amateur footage

### Variable Center

The camera center drifts slowly, simulating grip shifts.

**Tuning guide:**

* `drift amount` 0.02 for barely noticeable, 0.1 for visible wandering
* `change interval` 3s for frequent shifts, 10s for slow evolution

### Motion System

Ported from the Walking Mod. Adds procedural motion layers: breathing, natural pitch/roll/yaw movement, handheld shake and focus drift. All speed dependent. Stacks on top of the physics system for extra organic feel.

## Controls

Movement: WASD, Q/E (roll), R/F (vertical), H (reset)

Mouse look available with configurable sensitivity, activation key and axis inversion. Supports free look and arc horizontal modes.

Full gamepad support with configurable sensitivity, response curves, deadzones and axis mapping. Triggers control vertical movement. Shoulder buttons control roll. D pad controls zoom.

## Presets

Per car auto save and load. Presets stored as INI files. Export and import between setups. Auto saves every 30 seconds. Over 160 settings serialized per preset.

## UI Tabs

Tips, Camera Position, G Force Response, Hand vs G, Tracking, Breathing, Body/Camera Separation, Arc Zones, Wrist Physics, Sway, Shake, Inertia, Variable Center, Motion, Mouse Control, Gamepad, Zoom, Car Selection, Presets, Keybinds, Roll Control, Follow Car, Walking Mode.
