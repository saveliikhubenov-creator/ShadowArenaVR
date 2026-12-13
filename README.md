# Shadow Arena VR

Original Quest VR fighting prototype with a silhouette arena and controller tracked melee. No copyrighted Shadow Fight models, names, or audio are included.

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

1. Open the directory in Unity Hub using Unity 6 and install the matching Android Build Support module.
2. The editor script creates `Assets/Scenes/Arena.unity` on first import. Open the scene and enter Play mode for the desktop preview.
3. In Project Settings, enable XR Plug-in Management > OpenXR for Android. Enable the Meta Quest feature group in OpenXR settings. Use Active Input Handling = Both so the desktop preview also works.
4. Switch Build Profiles to Android and Build And Run to a Quest 2, 3 or 3S in developer mode.

The arena and characters are generated from Unity primitives; no download or asset license is needed. This is a source prototype and has not been compiled or headset tested in this environment. Its hand hits are motion and proximity based, not physical ragdoll collisions. It has no online play or standalone APK yet.
