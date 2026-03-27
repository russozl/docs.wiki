# TV Cams v1.1

Broadcast TV camera system for Assetto Corsa. Place fixed cameras around the track that automatically switch based on car position. Built for replay and broadcast use.

## Anchor Placement

Cameras are placed as anchors at specific positions on the track. Each anchor has a set of waypoints that define its coverage area. The camera sits at the anchor position and tracks cars moving through its waypoint zone.

Click to place the anchor position, then click along the road to add waypoints. The waypoints define where the camera should be watching. More waypoints give you finer control over the tracking path.

## Waypoint Based Tracking

Once active, the camera interpolates its look direction based on where the car is relative to the waypoints. The car's position is projected onto the waypoint path, and the camera smoothly follows. This means you get natural panning that follows the road geometry rather than just pointing at the car.

## 3D Debug Rendering

Enable debug rendering to see the anchor system visualized in 3D:

* Anchor positions shown as markers
* Waypoint paths drawn as connected lines
* Coverage zones (OBBs) shown as wireframe boxes
* Active anchor highlighted differently from inactive ones

This makes it easy to see gaps in coverage and adjust anchor placement. You can see exactly which sections of track are covered and which need more cameras.

## For Replays

The main use case is recording replays with broadcast quality camera work. Place your anchors once per track, save the layout, and every replay on that track gets automatic multi camera coverage. The system auto loads anchor presets when you load a track.

## Integration

Originally a standalone app (`russozl_tv_cams`), now also available as the Anchor mode inside OBS Chase Cam. The OBS integration adds per camera opt in, so only cameras set to anchor mode use the TV cam data. See [Anchor System](Anchor-System) for the full breakdown.
