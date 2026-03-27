# Mobile Camera v1.4.6

Cellphone camera simulation for Assetto Corsa. Simulates holding a phone inside or near a car with G force physics, hand shake, and tracking behavior. Single file CSP Lua app (~11k lines).

**Path**: `assettocorsa/apps/lua/russozl_mobile_cam`

## Camera Modes

**Helmet mode**: Phone mounted near the driver's head. Reacts to G forces as if someone is holding their phone up while wearing a helmet. Tighter movement range, more stable.

**Handheld mode**: Phone held freely by hand. More movement, more shake, bigger reactions to bumps and acceleration. Feels like a passenger filming from the seat.

**Cinematic mode**: Stabilized phone with virtual mirror disabled. Smoother movement for cleaner footage. Optionally calls `ac.disableVirtualMirror()` but only on activation (not per frame, which would cause flickering).

## G Force Physics

The camera reacts to the car's acceleration forces in real time. Hard braking tilts the phone forward. Cornering shifts it laterally. Bumps and curbs create vertical jolts. The response is physical, driven by the car's actual telemetry data rather than scripted animations.

## Jerk Response

Beyond just G forces, the system also responds to the rate of change of acceleration (jerk). Sudden impacts like hitting a curb or tapping the brakes create sharp camera movements that settle quickly. This is what makes it feel like a phone in someone's hand rather than a smoothly mounted camera.

## Car Tracking

The camera base position is `car.position` plus an offset in car local space. Default offset is (0.2, 1.4, -0.1) which puts it at roughly driver eye height. The GoPro mode camera module was used as reference for this approach since it's clean and reliable. `car.driverEyesPosition` is intentionally not used as it adds unnecessary complexity.

## Real Mirrors

For Free Camera mode, `ac.focusCar(carIndex)` is called to tell CSP which car is focused. Without this, real mirrors don't render in Free Camera. Called on activation and on car switch.

## Technical Notes

* `ac.isKeyDown()` expects Windows VK codes, not `ui.KeyIndex` values. Letters use `string.byte('W')`, special keys use their VK constants (Shift=16, Ctrl=17, etc.)
* `ac.storage{}` throws errors on undeclared keys. Every key must exist in the initial table.
* manifest.ini needs no `[CORE]` section for keyboard access
