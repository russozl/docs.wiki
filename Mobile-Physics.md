# Mobile Camera Physics

The physics system drives all camera movement. Nothing is animated, everything responds to the car's real telemetry.

## G Force Pipeline

The car provides acceleration data every frame. This is split into lateral (cornering), longitudinal (braking/acceleration) and vertical (bumps) components. Each component has its own multiplier and response curve.

High G forces trigger the amplification system which increases camera instability progressively. The more G the car pulls, the more the camera moves.

## Jerk Detection

Jerk is the rate of change of angular velocity (rad/s²). It detects sudden direction changes that a person's wrist would react to. A deadzone filters out constant forces so only abrupt changes create micro corrections. This is what makes braking zones and turn in points feel distinct.

## Hand Grip Model

The hand has a base grip strength that fluctuates. Under sustained G forces, fatigue builds up and the grip weakens. When forces drop, grip recovers. A surprise multiplier makes sudden events (like curb hits) cause extra camera movement.

## Arm Spring

Three independent springs (X/Y/Z) connect the phone to the body. Each has its own stiffness and damping. Max displacement limits prevent the arm from stretching too far. Soft limits apply resistance before the hard limit.

## Breathing

A sinusoidal breathing pattern moves the camera up and down. Frequency, amplitude and rotation amount are configurable. Irregularity adds variation so it does not look mechanical. Can be set to only activate when stationary.

## Body vs Camera Separation

Above the extreme G threshold, the camera and body move independently. The body follows the car at one speed, the camera at another (slower). This creates a natural lag effect during aggressive driving where the camera feels disconnected from the action.
