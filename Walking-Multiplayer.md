# Walking Mod Multiplayer

See other players walking around the track in real time. Characters appear as 3D animated avatars with full body movement.

## Position Sync

The mod broadcasts your position, velocity, yaw and movement state (idle, walking, running, crouching) to all other players. Updates happen every frame with interpolation for smooth remote player movement. Players not seen for 5 seconds are removed.

## What You See

Other players appear as procedurally animated characters with:

* Walking/running animations matching their speed
* Idle breathing when stationary
* Emote animations when triggered
* Eye focus tracking

## Third Person Mode

Press T or 1 to switch to third person. Camera pulls back behind your character at 3.5 meters distance, 1.0 meter height offset, 0.5 meters shoulder offset. Auto centers when moving. Collision detection pulls camera closer when geometry blocks the view. Extra distance while running.

## Synced Dancing

Walk up to another player and press G to invite them to dance. See the [Emotes](Walking-Emotes) page for details on the dance sync system.

## Race Referee

Integration with AssettoServer RaceChallenge. Press 0 to give the start signal, synced with the server race start system.

## Filming Other Players

Combine multiplayer with the Dolly system for cinematic shots of other players:

1. Set up a dolly path along a straight or corner
2. Have another player walk or drive through the scene
3. Enable tracking in the dolly tab to auto follow them
4. Play the dolly path while they perform emotes or drive by

The aimbot lock (B key) also works on other walking players, keeping them centered while you move freely.

## Requirements

* All players need the Walking Mod installed
* CSP multiplayer events must be enabled
* Works on any server with CSP
