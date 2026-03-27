# TV Cams Anchor Placement

How to place and configure TV cameras on the track.

## Placing a Camera

1. Drive to the position where you want the camera
2. Use F7 (free camera) to fly to the exact angle
3. In the Cameras tab click "New Camera"
4. Name it, choose tracking or static type
5. Click "Start Drawing Zone" to define the activation area
6. Click on the track to place waypoints (first = entry, last = exit)
7. Press ENTER to confirm

## Configuring the Zone

After placing, select the anchor and adjust:

* Width: how wide the detection covers the road
* Length: how far along the track
* Height: vertical extent
* Distance offset: move the zone closer or further from the camera
* Lateral offset: shift left or right

## OBB Setup

For precise control, enable OBB Detection on the anchor. This creates a rectangular volume that you can see in debug mode. The OBB has:

* Entry and exit points (defined by waypoints)
* Forward direction along the track
* Phase boundaries for zoom changes
* Curve adjustment for corners

## Rail Setup

For dolly cameras, set the anchor mode to "rail" and place multiple waypoints along the desired camera path. The camera interpolates between waypoints based on the car's position.

Configure the rail's detection width, camera height, tracking offset and human error amount.

## Debug Visualization

Enable the Debug checkbox to see all zones rendered on the track. Active zones show in color, inactive in gray. The car's position relative to each zone is visible in real time.

## Tips

* Place cameras slightly elevated for better angles
* Make zones wider than the road to avoid missed activations
* Use OBB for corners where precision matters
* Test by driving a full lap with debug enabled
* Human error at 20 to 30 percent makes tracking look real
