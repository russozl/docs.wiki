# Mobile Camera Modes

## Handheld (Default)

The camera simulates a phone held by hand. Full hand physics apply: grip strength, fatigue, tremor, breathing. The hand absorbs and amplifies G forces differently depending on your tuning. This is the main mode and where all the physics systems (arm spring, G force response, body separation, arc zones) are active.

**When to use:** Any replay where you want that handheld phone footage feel. Works for both calm street driving and aggressive track sessions depending on your settings.

**Key settings:**

* Grip strength and fatigue control how steady the camera stays over time
* Arm spring stiffness controls how rigidly the phone is held
* Tremor amplitude adds high frequency hand shake

## Follow Car

External view that follows the target car from a configurable distance and height. The camera stays behind the car and rotates to keep it centered.

**When to use:** Outside tracking shots, parade footage, following a lead car.

**Key settings:**

* `distance`: how far behind the car (3 to 15 meters typical)
* `height`: camera elevation above the car (1 to 5 meters)
* `lateral offset`: shift camera left or right of center for composition
* `look ahead`: prediction amount so the camera anticipates direction changes instead of reacting late. 0.5 for subtle, 1.5 for aggressive anticipation
* `smoothing`: how quickly the camera follows position changes. 0.3 for floaty cinematic, 0.9 for tight follow
* `roll amount`: tilt into corners. 0.0 for level horizon, 0.5 for natural lean

## Mouse Control

Two mouse control sub modes for manual camera operation:

**Free Look**: Full 360 degree mouse control. Click and drag or hold the activation key to look around freely. Good for scouting shots or manual panning.

**Arc Horizontal**: Mouse controls horizontal panning within the arc zone limits. The camera respects the arc zone system so you cant look past the configured yaw boundaries. Vertical is locked to physics. Good for controlled side to side filming while letting the physics handle the rest.

**Mouse settings:**

* `sensitivity`: 0.5 for slow precise panning, 2.0 for quick responsive control
* `activation key`: which button enables mouse look (default right click)
* `invert X/Y`: flip axes to match your preference
