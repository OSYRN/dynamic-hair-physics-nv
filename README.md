# Dynamic Hair Physics - New Vegas

Player-only movement for compatible vanilla and modded static hair. Based on **[hasaryo's Dynamic Hair Physics](https://www.nexusmods.com/skyrimspecialedition/mods/202053)**, with permission.

![Hair moving in game](hair-motion.gif)

## Install

Requires Fallout New Vegas 1.4.0.525 and [xNVSE 6.4.9](https://github.com/xNVSE/NVSE/releases/tag/6.4.9). Install the main ZIP with MO2 or Vortex, disable earlier versions, and launch with xNVSE. No ESP or extra physics framework is needed. Tested with TTW 3.4.

## Changes in 0.1.7

- Faster contacts and cached hair discovery. Parallel work uses private vertex buffers; game access stays on the main thread.
- Separate backpack contacts instead of expanding the torso around the pack.
- Subtle movement for eligible loose wisps, with pinned roots preserved.
- Visible static hat hair, including Simple Hairs. Hidden alternate shapes stay untouched.
- Built-in SMP coexistence: static hair can move while SMP handles its own hair.

Experimental. Automated checks do not certify every hairstyle or outfit. NPCs, wigs and skinned hair are unsupported. Short or tightly pinned styles may stay still. Backpacks may cause slight hair distortion. Some clipping can remain, including at hat brims. Painted strands within a single card cannot all move separately.

## Settings and removal

Settings: NVSE/Plugins/TTWPlayerHairPrototype.ini. Restart after changes. FineStrands, HatHair, BackpackCollision and ParallelContacts have separate switches. SMPMode=0 restores strict suspension when SMP is loaded; the default is 1.

To remove, close the game and disable the mod. Original hair and equipment files are untouched. See [PATCHING.md](PATCHING.md) for hair-menu and mesh compatibility.

## Credits and source

**hasaryo** created the original idea and core physics code. Thank you for permission to port it. [Full credits](CREDITS.md). New Vegas adaptation by **OSYRN**.

GPL-3.0-or-later, with the included exceptions. Download the named complete **Source ZIP** from [Releases](https://github.com/OSYRN/dynamic-hair-physics-nv/releases/latest). It includes matching source, tests and build commands. GitHub's automatic source archives contain these page files. See [BUILD.md](BUILD.md) and [VALIDATION.md](VALIDATION.md).
