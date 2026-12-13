# Shadow Arena VR

[Download the updated Unity project with Kenney models](https://github.com/saveliikhubenov-creator/ShadowArenaVR/raw/refs/heads/main/ShadowArenaVR-Kenney-Models-Unity.zip)

Original Quest VR fighting prototype with controller tracked melee. No copyrighted Shadow Fight models, names, or audio are included.

## Models

The project contains 262 FBX models from four Kenney CC0 packs: [Mini Arena](https://kenney.nl/assets/mini-arena), [Mini Dungeon](https://kenney.nl/assets/mini-dungeon), [Mini Characters](https://kenney.nl/assets/mini-characters), and [Fantasy Town Kit](https://kenney.nl/assets/fantasy-town-kit). Three bot models, scenery, and weapons are used in the arena. The remaining models are available in Assets/Resources/Kenney. Original License.txt files are in each pack folder.

## Controls

| Action | Quest Touch | Desktop preview |
| --- | --- | --- |
| Move | Left stick | WASD |
| Punch / slash | Swing either hand toward the bot | J / K |
| Block | Either grip | Space |
| Jump | Hold X with hands down; raise both hands and release X for a high jump | X |
| Throw shuriken | Right trigger when equipped | T |
| Open shop | Left secondary button (Y) | M |
| Shop selection / mode | Right stick vertical / horizontal | Tab / N |
| Buy / equip | A | Enter |
| Close shop / restart after defeat | B | M / R |

At startup the wrist shop is open. Start with 120 coins. Fists are free; knuckles cost 40, knife 65, katana 110 and shuriken 75. Wins award coins. Tournament has three fights; Survival continues indefinitely. Ninja, Ronin and Bruiser rotate with increasing speed and damage. The bot's HP floats above its head.

## Unity setup

1. Open the directory in Unity Hub using Unity 6000.6.3f1 and install the matching Android Build Support module.
2. Open Assets/Scenes/Arena.unity and enter Play mode for the desktop preview.
3. In Project Settings, enable XR Plug-in Management > OpenXR for Android. Enable the Meta Quest feature group in OpenXR settings. Use Active Input Handling = Both so the desktop preview also works.
4. Switch Build Profiles to Android and Build And Run to a Quest 2, 3 or 3S in developer mode.

The updated scene was launched in Unity 6000.6.3f1 and the imported bot and environment models were visible without console errors. Quest headset controls and Android build have not been tested. Hand hits are motion and proximity based, not physical ragdoll collisions. There is no standalone APK yet.
