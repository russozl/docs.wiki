# Handheld Shake

Five layer multi frequency shake system that simulates a human holding a camera. Each layer represents a different physical source of hand movement, from gross body motion down to finger micro tremor.

## Frequency Layers

**Body sway (0.3 Hz)**: The slow weight shifting of a person standing. Full body rocking back and forth. Longest period, largest amplitude. This is what makes the frame drift slowly left and right.

**Weight shift (0.7 Hz)**: Shifting weight between feet. Slightly faster than body sway, different phase. Adds variation to the drift pattern so it doesn't look like a simple sine wave.

**Breathing (1.8 Hz)**: Chest expansion and contraction. Primarily vertical movement. Subtle but noticeable, especially on longer focal lengths. About 18 breaths per minute which is a normal breathing rate under mild exertion.

**Hand tremor (8.5 Hz)**: Involuntary hand shake. The fast, small oscillation everyone has when trying to hold something still. This is what makes the image "vibrate" slightly. Most visible when zoomed in.

**Finger micro (11 Hz)**: Tiny high frequency movement from fingers gripping the camera. Barely visible at normal focal lengths but adds texture to the shake. Prevents the image from ever being truly static.

## Phase Offsets

Each layer runs at its own phase offset so they don't all peak at the same time. Without phase offsets, all layers would hit their maximum displacement simultaneously, creating an unnaturally large periodic bump. The offsets ensure the combined motion looks random and organic.

## Harmonics

Each layer adds harmonic overtones at integer multiples of its base frequency with decreasing amplitude. This breaks the pure sine wave pattern that the human eye can detect as artificial. Real hand movement isn't sinusoidal; it's noisy and irregular. The harmonics approximate that.

## Controls

**Intensity slider**: Master control that scales all layers together. 0 = no shake, 1 = full shake.

**Per layer weights**: Individual multipliers for each frequency layer. Want more breathing motion but less hand tremor? Adjust the weights independently. These are exposed in the UI as sliders under the shake section.

## Integration

The shake system generates a 3D offset vector each frame. This offset gets added to the camera position after all other position calculations are done. It works with any camera mode since it's applied as a final pass.
