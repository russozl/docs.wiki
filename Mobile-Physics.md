# Mobile Camera Physics

The physics system drives all camera movement. Nothing is animated. Everything responds to the car's real telemetry data every frame.

## G Force Pipeline

The car provides acceleration data every frame. This splits into three components:

* **Lateral** (cornering): pushes the camera sideways during turns
* **Longitudinal** (braking/acceleration): pushes forward under braking, back under acceleration
* **Vertical** (bumps): jolts the camera on curbs and rough surfaces

Each component has its own multiplier and response curve.

**Tuning guide:**

* For street cruising: lateral 0.5, longitudinal 0.4, vertical 0.3. Gentle and smooth
* For track replays: lateral 1.0, longitudinal 0.8, vertical 0.6. Camera reacts to every input
* For drift content: lateral 1.5, longitudinal 0.6, vertical 0.4. Emphasize the sideways forces
* The `amplification` system progressively increases instability at higher G. Set the curve to start ramping at 0.5G and max out at 3G for natural buildup. Below 0.5G the camera stays calm

## Jerk Detection

Jerk is the rate of change of angular velocity (rad/s squared). It detects sudden direction changes that a wrist would react to. This is what makes braking zones and turn in points feel distinct from steady state cornering.

**Tuning guide:**

* `deadzone`: filters out constant forces. Set to 0.5 so only abrupt changes register. Lower values (0.1) make the camera twitchy, higher values (1.0) only react to violent direction changes
* `multiplier`: scales the jerk response. 0.5 for subtle wrist corrections, 1.5 for exaggerated micro shakes on every bump
* The jerk system stacks on top of G force response. If you already have high G multipliers, keep jerk lower to avoid double dipping

## Hand Grip Model

The hand has a base grip strength that fluctuates over time.

**Tuning guide:**

* `base grip`: 0.7 is a firm hold, 0.4 is casual and loose
* `fatigue rate`: how fast grip weakens under sustained G. At 0.5, a 3G corner will noticeably weaken grip within 2 seconds. At 0.1, it takes much longer
* `recovery rate`: how fast grip returns when forces drop. 0.3 for slow recovery (camera stays wobbly for a while after a hard section), 0.8 for quick snap back
* `surprise multiplier`: scales the grip loss on sudden events (curb strikes, collisions). At 2.0, hitting a curb causes a visible camera jolt. At 0.5, it barely registers
* The interplay between fatigue and recovery is what gives the camera a memory. After a hard sequence of corners the camera is noticeably less stable than at lap start

## Arm Spring

Three independent springs (X, Y, Z) connect the phone to the body.

**Tuning guide:**

* `stiffness X/Z` (horizontal): 5 for loose swing, 15 for rigid mount. Lower values let the phone swing out during cornering
* `stiffness Y` (vertical): usually 2 to 3 points higher than horizontal because gravity helps stabilize vertical movement
* `damping`: 0.3 for bouncy (phone oscillates after each bump), 0.8 for controlled (phone settles quickly)
* `max displacement`: hard limit on arm extension. 0.15m for tight, 0.4m for dramatic stretch during high G
* The soft limit zone applies progressive resistance before the hard limit, preventing the phone from suddenly hitting a wall

## Breathing

Sinusoidal pattern moving the camera up and down with subtle rotation.

**Tuning guide:**

* `frequency`: 0.25 Hz is calm breathing (4 second cycle), 0.4 Hz is slightly elevated
* `amplitude`: 0.01m is barely visible, 0.03m is noticeable chest rise
* `rotation amount`: adds slight pitch to the breathing. 0.5 degrees is natural
* `irregularity`: randomizes the cycle slightly. 0.1 for steady breathing, 0.4 for more human variation
* Set breathing to stationary only if you want it to disappear during driving. Otherwise it adds a nice base layer at all times

## Body vs Camera Separation

Above the configured G threshold, the camera and body decouple. The body follows the car. The camera follows the body but slower, creating natural lag.

**Tuning guide:**

* `threshold`: 2.5G is default (only extreme moments). Try 1.5G for drift content where you want constant disconnection
* `body speed`: how fast the body tracks the car. Keep at 0.9+
* `camera speed`: how fast the camera tracks the body. 0.3 for heavy cinematic disconnect, 0.7 for subtle
* The difference between body speed and camera speed is what creates the visual separation. Bigger gap = more dramatic effect
* This system is what makes aggressive driving look aggressive. Without it, the camera rigidly follows and high G moments feel flat
