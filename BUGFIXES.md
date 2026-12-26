# Bug Fixes and Engine Notes

## Bug Fixes

None yet, because work has not started. Fixes will be listed here with what we saw, the cause and the change.

## Engine Notes

These come from the Borderlands 1 project, which uses the same engine. They were learned in the Vita3K emulator and should save time here.

- **Package sizes:** the game can hang if a package's real size differs from the size in its file table.
- **Shared names:** objects with the same name are shared between packages, and the first package loaded wins.
- **Models in use:** replacing a model the game is still using can crash it or mix up textures.
- **Weapon materials:** most read the green channel of the base texture as grayscale. Sniper rifles read blue.
- **Glow:** the blue channel controls the glow on elemental guns, so a full blue channel makes the whole gun glow.
- **Normal maps:** DXT1 lit a character wrongly. PVRTC 2BPP looked right.
- **Videos:** the game needs a specific version of the Bink format.
