# Phone Camera

Second Order Dynamics spring system applied to mouse input in the Walking Mod. Simulates the feel of holding a phone camera where your inputs are filtered through physical inertia. Implemented in `mouse.lua`.

## How It Works

Instead of mouse input directly controlling the camera angle, the input passes through a spring system. The spring has mass and damping, so quick mouse movements cause the camera to overshoot slightly and settle, just like a real phone screen would lag behind your hand movement.

The system uses a second order differential equation solved with semi implicit Euler integration each frame.

## Parameters

Three numbers control the spring behavior:

**f (frequency)**: How fast the spring oscillates. Higher values make the camera more responsive. Lower values make it sluggish and floaty. This is the natural frequency in Hz.

**z (damping)**: Controls how quickly oscillation dies out. At z=1 the system is critically damped (no overshoot, fastest settling). Below 1 is underdamped (bouncy overshoot). Above 1 is overdamped (slow, no bounce).

**r (response)**: Initial response multiplier. Controls how aggressively the spring reacts to the first frame of input. Higher values give snappier initial response even with low frequency.

## Presets

Three built in presets that set f/z/r combinations:

* **Tight**: High frequency, critically damped. Responsive but smooth. Feels like a newer phone with good stabilization.
* **Loose**: Lower frequency, underdamped. Noticeable lag and slight overshoot. Feels like holding a phone casually.
* **Cinematic**: Very low frequency, underdamped. Heavy lag with smooth follow. Good for slow panning shots.

## Why Springs

A simple lerp or low pass filter gives you smoothing but no physical character. Springs have overshoot, settling time, and frequency response that match how real physical objects move. When you watch phone footage, the camera doesn't just smooth, it bounces and settles. The spring model captures that naturally.

See also: [Spring Camera](Spring-Camera) for the full math breakdown.
