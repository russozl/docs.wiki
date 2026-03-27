# Anchor System

The anchor system lets you place TV broadcast cameras around the track. Each anchor is a fixed camera position with waypoints that define where it looks and when it activates. Originally built as `russozl_tv_cams`, now integrated into OBS Chase Cam as the "anchor" camera mode.

## Setup

1. Set a camera to **Anchor** mode in OBS Chase Cam
2. Check **Enable TV Cameras** in the anchor settings
3. Place anchors around the track using the placement tool

## Creating Anchors

Click on the track to place an anchor position. Then add waypoints along the road to define the camera's coverage zone. The camera will track cars passing through its zone and smoothly follow them.

* **Click** to place waypoints
* **Backspace** to undo last waypoint
* **Enter** to finish the current anchor
* **Escape** to cancel

The `anchorUI.isMouseOverUI` check prevents accidental placement when clicking UI elements.

## Zone vs Rail Modes

**Zone mode**: Uses an OBB (Oriented Bounding Box) around the waypoints. Any car inside the box triggers the camera. Good for corners and wide areas where you want broad coverage.

**Rail mode**: Camera follows the waypoint path like a rail. The car's position is projected onto the path and the camera interpolates along it. Better for straights and sections where you want precise framing.

## OBB Detection

Each anchor generates an oriented bounding box from its waypoints. The system checks every frame whether the focused car is inside any anchor's OBB. When a car enters, that anchor activates. When it leaves, the system transitions to the next anchor or falls back to chase mode.

## Human Error Simulation

The camera tracking isn't perfectly robotic. Small delays and slight overshoot simulate a real camera operator. The transition delay system (`checkTransitionWithDelay`) holds the current anchor briefly before switching, preventing rapid cuts when a car is near the edge of two zones.

## Auto Activation

When the focused car moves through the track, anchors activate and deactivate automatically based on proximity. No manual switching needed. The `lastAnchorParams` cache keeps the previous camera data during transitions so there's no visual snap.

If no anchor covers the car's current position, the camera falls back to chase mode automatically.

## Saving Presets

Anchor layouts save per track. When you load a track, the system checks for existing anchor presets and loads them automatically. You can also manually save and load from the UI.

## Video Tutorial

Step by step anchor placement walkthrough: https://github.com/russozl/tuto-anchor-system
