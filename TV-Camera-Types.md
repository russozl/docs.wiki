# TV Cams Camera Types

## Tracking Camera

Follows the car smoothly as it passes. The camera pans and tilts to keep the car in frame.

Settings:
* Tracking speed: how fast the camera follows
* Dead zone: angle tolerance before the camera starts moving (default 3 degrees)
* Height offset: how high above the car the camera aims (default 0.8m)
* Human error: adds imperfection (0 = robotic, 0.3 = professional cameraman, 1 = amateur)
* Tracking limit: percentage of movement the camera completes (1 = full tracking, 0.5 = lazy follow)

The tracking system predicts the car's future position to reduce lag. Overshoot and micro corrections make the movement feel natural.

## Static Camera

Fixed angle, does not track the car. Instead it shakes when the car passes close. The shake intensity scales with proximity and car speed.

Settings:
* Shake intensity: overall strength (0 to 1)
* Distance max: how far away the car can be and still cause shake (default 50m)

Good for barrier mounted cameras, bridge overhead shots, or any position where a real camera would be bolted down.

## Choosing Between Types

Use tracking for:
* Corner entry/exit where you want to follow the car through
* Long shots where the car crosses the frame
* Any position where a real cameraman would be panning

Use static for:
* Straights where the car passes at high speed
* Overhead bridges
* Close up positions where tracking would be too fast
* Atmosphere shots (parked camera shaking as cars fly by)
