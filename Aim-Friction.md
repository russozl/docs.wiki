# Aim Friction

Friction based aim assist in the Walking Mod that slows camera rotation when you're looking near a car. No snapping, no magnetism. Just resistance. Your camera moves slower when pointing at something interesting.

## How It Works

Each frame, the system checks the angle between your camera's forward direction and the direction to each car. This is a dot product check. If the angle is within the outer radius, friction starts. The closer you are to looking directly at the car, the stronger the friction.

The friction multiplier scales your mouse input down. At the outer edge of the radius, friction is minimal. At the inner radius and closer, friction is at full strength. Between the two radii it interpolates smoothly.

## Parameters

* **outerRadius**: The angle (in degrees) where friction begins. When the car is within this cone from your look direction, friction starts applying.
* **innerRadius**: The angle where friction reaches full strength. Closer than this and friction is at its maximum.
* **strength**: How much the mouse input gets reduced at full friction. 0.5 means your sensitivity is halved. 1.0 would freeze the camera completely (don't do that).

## Dot Product Check

The system computes `dot(cameraForward, directionToCar)`. Since both vectors are normalized, the dot product gives the cosine of the angle between them. Converting to angle and comparing against the radius thresholds determines friction intensity.

This runs for every car on the server each frame, but it's just a few vector operations per car so performance impact is negligible.

## Why Friction Instead of Snapping

Snap based aim assist fights your input. It decides where you should look and overrides your movement. Friction just makes it easier to stay on target by reducing sensitivity in the right areas. You're always in full control of the direction, the camera just moves slower near interesting targets. It feels like your mouse is dragging through something thick rather than being pulled somewhere.

This approach works well with the phone camera spring system since both are modifying the same input pipeline. Friction reduces the input, then the spring smooths whatever comes through.
