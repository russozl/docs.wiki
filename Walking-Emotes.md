# Walking Mod Emotes

25 emote animations available. Each has its own animation speed tuned to feel natural. When an emote plays, the avatar stays in place and the camera enters free mode so you can film your character from any angle.

## Dance Emotes

Brooklyn Uprock, Silly Dancing, Rumba Dancing, Bboy Hip Hop Move, Breakdance 1990, Breakdance Freeze, Flair, Hip Hop Dancing, Robot Hip Hop, Samba Dancing

## Action Emotes

Cheering, Jump, Leaning, Pointing, Waving, Salute, Death, Golf Drive, Looking, QB Pass, Shoved Reaction, Singing, Talking Phone

## Vehicle Emotes

Entering Car, Exiting Car

## Synced Dancing (Multiplayer)

10 dance emotes support synced multiplayer dancing. Walk up to another player (within 10 meters, facing each other) and press G to send a dance invite. The other player presses Y to accept or N to reject.

When accepted, both players perform the same dance in sync. UDP keeps the phase aligned between dancers.

## Adding Custom Emotes

You can add your own animations using the Mixamo to KSANIM pipeline:

1. Pick an animation on Mixamo, download as FBX (60fps, With Skin, no Keyframe Reduction)
2. Import into Blender, retarget bones to the `DRIVER:RIG_*` naming
3. For emotes: keep XYZ root motion in bones (natural body movement, don't zero it)
4. Run Foot IK pass to keep feet grounded (Body IK for breakdance/inversions)
5. Export as KSANIM and place in the emotes folder

Each emote has a per emote speed calculated as `1 / (frames / 60)` to match the original Mixamo timing. The animation pipeline page has the full workflow details.

## Controls

Default emote keys: 2 through 8. Rebindable in keybinds settings.
Dance invite: G, Accept: Y, Reject: N
