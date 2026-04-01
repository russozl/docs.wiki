# Troubleshooting

Common issues and how to fix them.

## CSP version too old

**Symptom**: App doesn't load, or crashes on startup with script errors.

**Fix**: Update to CSP v0.1.80 preview 348 or newer. The apps use CSP APIs that don't exist in older versions. Get the latest preview from the CSP Patreon or wait for stable release.

## Module execution failed (wrong folder)

**Symptom**: Error in console saying module couldn't be found or executed.

**Fix**: Check that you copied the app folder to the correct location: `assettocorsa/apps/lua/`. The folder name must match exactly. Don't rename the folder. Don't put it inside another subfolder. The structure should be `apps/lua/obs_chase_cam/obs_chase_cam.lua` (app folder directly inside `apps/lua/`).

## OBS not showing camera

**Symptom**: App is running in AC but OBS shows nothing or shows the wrong thing.

**Fix**: Go to CSP settings in Content Manager. Under **Small Tweaks**, find and enable **OBS Integration**. Without this, the app can't send frames to OBS. Also make sure your OBS Game Capture source is pointing at the Assetto Corsa process.

Both OBS and AC must be running on the same GPU. If you have multiple GPUs, make sure both applications are assigned to the same one.

## YEBIS alpha ghosting

**Symptom**: Ghost images or overlay artifacts from the game camera bleeding into the OBS shot.

**Fix**: This was fixed in v5.5. Update to the latest version.

## Anchor not activating

**Symptom**: You placed anchors but the camera doesn't switch to them.

**Fix**: Two things need to be true:
1. **Enable TV Cameras** must be checked in the anchor settings
2. The camera must be set to **Anchor** mode (not Chase or any other mode)

If both are set correctly and it still doesn't activate, check that your anchors actually have waypoints (not just anchor positions). An anchor without waypoints has no detection zone. Also verify the car is actually driving through the anchor's coverage area by enabling debug rendering to see the OBB zones.

## NeckFX flickering in mirror mode

**Symptom**: Camera flickers when using mirror mode with NeckFX sub mode.

**Fix**: Fixed in v5.5. Update to the latest version.

## Car flickering at high speed

**Symptom**: The car model flickers or disappears in the OBS output at high speeds.

**Fix**: Fixed in v5.5 with the rendering pipeline rewrite. Update to the latest version.

## Virtual mirror flickering (Mobile Camera)

**Symptom**: Virtual mirror flickers on and off.

**Fix**: Use Cinematic mode only when you need it. The virtual mirror disables automatically in Cinematic mode. If the mirror flickers in other modes, make sure you're running the latest version.
