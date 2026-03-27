# Configs Format

All camera apps use INI based configuration files with per camera settings. Configs live in the app's `preset/` folder and auto save/load.

## INI Structure

Each camera's settings are stored as key value pairs in INI format:

```ini
[CAMERA_1]
MODE=chase
MIRROR_TYPE=cockpit
FOV=56
SHAKE_INTENSITY=0.3
APP_ACTIVE=true

[CAMERA_2]
MODE=anchor
FOV=40
APP_ACTIVE=true
```

Mode is stored as a string (`chase`, `helicopter`, `game`, `anchor`, `mirror`). Mirror type is stored separately as `MIRROR_TYPE` when the mode is mirror.

## Per Camera Persistence

Every camera has its own section in the config. Changing settings on Camera 1 doesn't affect Camera 2. The app swaps which `settings` reference is active before updating each camera's module, so module code reads from the correct camera's data.

## Auto Save

Global config auto saves every 30 seconds. Per car presets also save on the same timer plus on app unload (`onUnload` callback). This means your settings persist even if AC crashes, with at most 30 seconds of lost changes.

## Per Car Presets

Each car can have its own preset file. When you switch cars, the app looks for a preset matching the current car ID and loads it. If none exists, it uses the default settings. Presets save automatically.

## Per Track Anchor Presets

Anchor layouts (TV camera positions and waypoints) save per track. When a track loads, the anchor system checks for an existing preset for that track and loads it automatically. This way you set up your TV cameras once per track and they're always there.

## Manual Save/Load

Beyond auto save, you can manually save and load configs from the UI. The save button writes the current state to a named preset file. Load replaces the current settings with a saved preset. Useful for switching between different setups quickly.

## Config Paths

OBS Chase Cam uses `getDebugConfigPath()` for debug/anchor settings and standard config functions for camera settings. All files end up in the `preset/` subfolder inside the app directory.

## Editing Configs Manually

Since they're plain INI files, you can edit them in any text editor. Just make sure the app isn't running when you edit (or your changes will be overwritten by the next auto save). Key names and valid values match what the UI shows.
