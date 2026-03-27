# CSP Requirements

Minimum requirements to run the camera apps.

## Custom Shaders Patch

**Minimum version**: CSP v0.1.80 preview 348

The apps rely on CSP Lua APIs that were introduced in this version. Older versions will either fail to load the apps or crash with missing API errors. Using the latest preview is recommended since newer previews include bug fixes and performance improvements.

## OBS Integration

Must be enabled in CSP settings for OBS Chase Cam to work.

**Where to find it**: Content Manager > CSP Settings > Small Tweaks > OBS Integration

This flag tells CSP to initialize the GeometryShot rendering pipeline and expose the OBS API to Lua apps. Without it, calls to the OBS rendering functions silently fail and OBS receives no frames.

## Same GPU

OBS and Assetto Corsa must run on the same GPU. The GeometryShot system shares GPU resources between AC and OBS. If they're on different GPUs (common on laptops with integrated + discrete), the shared textures can't be accessed and OBS shows a black screen.

On laptops, force both AC and OBS to use the discrete GPU in your graphics driver settings.

## 64 bit Windows

Required. The apps are tested on 64 bit Windows 10 and 11. 32 bit systems are not supported by modern CSP versions anyway.

## Content Manager

Not strictly required but strongly recommended. Content Manager provides the UI for enabling CSP apps, adjusting CSP settings (like OBS Integration), and managing presets. You can technically run without it by editing config files manually, but there's no reason to.

## Hardware Recommendations

No specific hardware floor beyond what AC and CSP already require. The GeometryShot rendering adds GPU load proportional to the number of active cameras and their resolution. Each active OBS camera is essentially rendering the scene an additional time. Two cameras = roughly double the GPU rendering load of one. Keep this in mind on mid range hardware.

Post processing effects (DOF, vignette, etc.) add minimal overhead since they're simple full screen shader passes.
