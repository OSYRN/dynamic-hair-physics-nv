# Hair compatibility

Megaton Hairs works without a physics patch. Install its main file; the EGM file is optional and changes the fit to the face. Leave it off if it worsens the fit on a custom race. Choose a supported static hairstyle and restart the game after installing this update.

## Hair missing from the menu

This is a race compatibility issue. In xEdit:

1. Load your hair mod, race mod and existing patches.
2. Copy the final winning **Race** record into a new patch ESP.
3. Add the new **Hair** records to its **Hairs (HNAM)** list. Keep its existing choices and every other race setting.
4. Load the patch after both mods and any earlier race patches.

For TTW, preserve its child/adult race links. The Megaton vanilla-races ESP changes other race data too; do not let it replace a TTW or custom-race patch without forwarding those changes.

## Hair with hats

Install Simple Hairs normally. Its bundled INI already supports Mannequin Races. Other custom races may need an entry in Simple Hairs' own Config/SimpleHairs.ini; that controls its hat swap, not this physics plugin. This update handles the visible static variant automatically. No extra physics patch or invisible hat is required for that variant to move. Clipping with hat brims can remain.

## Hair stays still

Check **TTWPlayerHairPrototype.log** beside FalloutNV.exe. With MO2 RootBuilder, it may move to **Overwrite/Root** after exit.

- **BOUND PLAYER ONLY** means the shape was accepted. Short or tightly pinned hair may barely move.
- **source NIF contains SMP metadata** means SMP owns that hair. This mod leaves it alone, even if SMP is disabled.
- **unreadable**, **unknown**, **skinned**, **shared** or **unsupported** means the safety checks rejected it. Send the log and the exact hair-mod version when reporting it.
- If **ExcludeModels** lists the style in the INI, remove only that entry and restart.

## For mesh authors

The current runtime supports private, unskinned **NiTriShape / NiTriShapeData** hair. The normal visible shape should be named **NoHat**; the engine exposes it as **FaceGenHairNoHat**. Visible static **Hat** shapes are also supported when HatHair=1. Hidden alternate shapes are skipped. This was tested with Simple Hairs and both the normal Recon beret and Invisible 1st Recon Beret.

If an otherwise compatible static mesh has a different shape name, copy its NIF into a separate patch mod using the same folder path. In NifSkope, rename only the normal hair shape to **NoHat**, then load the patch after the original and test the log. Keep a genuine hat variant named **Hat** so the game can choose it. Keep the original as a backup. Do not rename hat hair to NoHat, or change vertex order, skinning or SMP metadata to force acceptance. Mesh naming alone cannot fix rigged, shared or unsupported geometry.

SMP coexistence is built in. **SMPMode=1** allows validated static hair alongside SMP; **SMPMode=0** restores the older behavior of suspending this mod whenever SMP is loaded. No extra framework is required.

## Backpacks and finer movement

BackpackCollision=1 fits separate contacts for recognized, skinned backpack geometry with a supported spine anchor. It does not change the backpack mod. Integrated outfit meshes, unskinned accessories and unusually shaped packs may still clip or fall back to torso protection.

FineStrands=1 adds up to MaxFineStrands short child guides within the existing guide/node limits. FineStrandMotion controls their motion strength. Roots remain pinned. The plugin cannot split a painted texture strand from the card that contains it.

ParallelContacts=0 disables the new parallel contact pass for troubleshooting. Collision and displacement limits remain active.
