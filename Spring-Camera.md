# Spring Camera

Second Order Dynamics system used across multiple camera apps. This is the math behind the phone camera, spring based chase cam, and handheld shake systems.

## The Differential Equation

The system models a damped harmonic oscillator:

```
y'' + 2*z*w*y' + w^2*y = w^2*x
```

Where:
* `y` is the output (camera position/angle)
* `x` is the input (target position/mouse input)
* `w = 2*pi*f` is the angular frequency
* `z` is the damping ratio
* The right side `w^2*x` drives the system toward the input

## Parameters

**f (frequency)**: Natural frequency in Hz. How fast the system wants to oscillate. Higher f = faster, more responsive. Lower f = slower, more sluggish. Think of it as the "weight" of the camera. Heavy cameras have low frequency.

**z (damping ratio)**: Controls oscillation decay.
* z < 1: Underdamped. The camera overshoots and bounces before settling. Lower values = more bouncy.
* z = 1: Critically damped. Fastest settling with no overshoot. Clean and responsive.
* z > 1: Overdamped. No overshoot but slower than critically damped. Feels sluggish.

**r (response)**: Initial response gain. Multiplies the first frame of velocity input. Higher r means the camera jumps faster on new input even if the frequency is low. Useful for getting snappy initial response with a heavy (low f) camera.

## Underdamped vs Critically Damped

For camera work, underdamped (z around 0.5 to 0.8) usually looks more natural. Real cameras overshoot slightly when a human operator pans. Critically damped (z = 1) looks "too perfect" for handheld simulation but works well for smooth cinematic tracking.

## Semi Implicit Integration

The spring is integrated each frame using semi implicit Euler:

```
velocity += acceleration * dt
position += velocity * dt
```

Semi implicit (symplectic) Euler is used instead of explicit Euler because it conserves energy better. Explicit Euler adds energy each frame and the system can blow up. Semi implicit stays stable even at low framerates, which matters when AC drops frames.

## Where It's Used

* **Phone Camera** (Walking Mod): Spring on mouse input. f/z/r presets for different phone feels.
* **OBS Chase Cam**: Spring on camera position following the car. Smooth tracking with physical overshoot.
* **Handheld Shake**: Springs driving each shake frequency layer independently.

The same core math, just with different parameter values for each use case.
