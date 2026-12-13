# Shadow Arena VR

[Download the latest Unity project: black ninja and articulated hands](https://github.com/saveliikhubenov-creator/ShadowArenaVR/raw/refs/heads/main/ShadowArenaVR-Ninja-Hands-Unity.zip)

Original Quest VR fighting prototype. No copyrighted Shadow Fight models, names or audio are included.

## Characters and hands

The player avatar is a rigged black ninja FBX from [Grab3D](https://grab3d.com/models/characters/ninja/) (CC0 1.0, AI-assisted; license included in Assets/Resources/Characters). In VR the player body is hidden from the headset camera to avoid clipping through the face, while the two hands remain visible. The hands use stylized glove geometry with five articulated fingers each; controller position and rotation move them, grip curls all fingers, and trigger curls the index finger. Punch with a closed fist and a forward swing. These are not photorealistic hand scans or physics-simulated fingers.

Three different stylized human bots rotate through the tournament. The project also includes 262 FBX models from [Kenney](https://kenney.nl/) CC0 packs: Mini Arena, Mini Dungeon, Mini Characters and Fantasy Town Kit. Licenses are included with each pack.

## Controls

| Action | Quest Touch | Desktop preview |
| --- | --- | --- |
| Move | Left stick | WASD |
| Make a fist / block | Grip; trigger bends index finger | F/G pose hands; Space blocks |
| Punch / slash | Swing a closed fist or equipped weapon | J / K |
| Jump | Hold X with hands down; raise both hands and release X | X |
| Throw shuriken | Right trigger when equipped | T |
| Open shop | Y | M |
| Shop selection / mode | Right stick vertical / horizontal | Tab / N |
| Buy / equip | A | Enter |
| Close shop / restart | B | M / R |

The wrist shop starts open with 120 coins. Knuckles cost 40, knife 65, katana 110, shuriken 75. Tournament has three rounds; Survival continues. Bot HP floats above its head.

## Open in Unity

1. Extract the ZIP and open the extracted folder in Unity Hub using Unity 6000.6.3f1.
2. Open Assets/Scenes/Arena.unity and press Play for the desktop preview.
3. For Quest 2/3/3S, install Android Build Support, enable OpenXR for Android and its Meta Quest feature group, then use Build And Run with a developer-mode headset.

The earlier Kenney scene launched in Unity. The new ninja and hands have not been verified in Play Mode: the separate headless import could not connect to the local Unity Licensing Client. The headset controls and Android build are untested. This is a Unity project, not an APK.
