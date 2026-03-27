# TV Cams v1.6.6

Broadcast style camera system for Assetto Corsa. Place cameras around the track, define activation zones, and the system automatically switches between them as cars drive through. Designed for cinematic replays and live event coverage.

The anchor system from TV Cams was later ported to OBS Chase Cam for OBS mirror integration.

## How It Works

You place cameras at specific positions on the track. Each camera has an activation zone (the area where it should take over). When the target car enters a zone, that camera activates. When the car leaves, the system falls back to the GoPro chase camera.

Multiple cameras can cover a full lap. The system handles transitions and priority when zones overlap.

## Camera Types

### Tracking Camera
Follows the car smoothly like a real cameraman panning. Has human error simulation for natural imperfection. Configurable tracking speed, dead zone, height offset and overshoot.

### Static Camera
Fixed position and angle. Adds shake when the car passes close, based on proximity and speed. Good for mounted cameras on barriers or bridges.

## Detection Methods

### Circle Detection
Simple radius based. The camera activates when the car is within a set distance. Easy to set up but imprecise on long straights.

### Cone Detection
Combines angle and distance. Only activates when the car is within a cone shaped volume in front of the camera. Better for directional cameras.

### OBB Detection (Oriented Bounding Box)
The most precise method. Defines a rectangular volume on the track with entry and exit points. Has three phases (entry, middle, exit) that can trigger different zoom levels.

Dimensions are configurable: length, width, height. Supports curve offset for corners. Click to place waypoints to define the volume interactively.

### Spline Based
Uses the track's normalized spline position (0 to 1). Set a start and end point on the spline and the camera activates in that range. Simple but effective for quick setups.

## Zoom System

Dynamic zoom that changes based on where the car is within the zone.

Phase mode splits the zone into entry (wide), middle (medium) and exit (tight) with configurable FOV for each phase.

Keyframe mode uses custom progress/FOV pairs for full control over the zoom curve.

Interpolation options: linear, smooth, s curve.

## Rail System (Camera Dolly)

A camera that moves along a path of waypoints to follow the car. Three independent control systems run simultaneously:

1. Position: the camera's location on the rail, interpolated between waypoints
2. Intention: predicts where the car will be and adjusts the target
3. Orientation: controls where the camera looks with pan speed limits

Human error simulation adds breathing and micro tremor to the orientation for a natural cameraman feel.

## Fallback Camera

When no TV camera is active, the system falls back to a GoPro style chase camera. Offset behind and above the car, with shake based on acceleration and engine vibration. Configurable offset, FOV and shake intensity.

## Preset Compatibility

TV Cams presets are compatible with OBS Chase Cam. Anchor configurations saved from TV Cams can be loaded in OBS Chase Cam and vice versa. Settings are saved per track.
