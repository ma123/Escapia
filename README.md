# Escapia

An action horror platformer for Android, made in Unity. *When you're going through hell, don't stop.*

The hero is imprisoned in a pseudo-hell by its lord, condemned to eternal suffering, with one way out: fight through ten levels of traps and monsters, defeat the lord of hell, and escape. A heavy iron ball chained to his leg keeps him from jumping, so he has to rely on his broken, badly healed hands, and on the bones he can throw.

<p align="center">
  <img src="Kampan/Snimka_obrazovky_2016-04-14-21-22-13-730.jpeg" width="32%" alt="Main menu" />
  <img src="Kampan/Snimka_obrazovky_2016-04-14-21-22-30-940.jpeg" width="32%" alt="The hero facing a monster" />
  <img src="Kampan/Snimka_obrazovky_2016-04-14-21-24-21-499.jpeg" width="32%" alt="A level in pseudo-hell" />
</p>

## Gameplay

- **On-screen controls:** move left and right, crouch, punch, and throw bones. Throwing costs one coin per bone.
- **Ten levels** chosen from a level selector; each finished level unlocks the next.
- **Enemies:** five kinds of monsters that patrol, wait, rise from the ground, or shoot, plus the final boss, the Purple Leviathan, whose hearts you have to destroy.
- **Level pieces:** spikes, trampolines, elevators, coins, and extra lives.
- Health bar, hit knock-back, particle effects, and separate music and sound-effect settings. Coins and unlocked levels are saved.

## Project

| | |
| --- | --- |
| Engine | Unity 5.3.5f1 |
| Platform | Android (package `sk.ag.escapia`) |
| Language | C# |

```text
Assets/
├── Scenes/              MainMenuScene, LevelSelector, levels 1–10
├── Scripts/
│   ├── Game/Player/     Movement, crouch, attack, bone gun, health, camera
│   ├── Game/Enemy/      Enemy1–5 behaviours, boss, Leviathan hearts, bullets
│   ├── Game/Collection/ Coins, lives, end of level
│   ├── Game/            Spikes, trampolines, elevators, sound, pause panel
│   ├── LevelSelector/   Level unlocking
│   └── MainMenu/        Menu panels, sound settings
├── Animation/, Graphics/, Prefabs/, Sounds/, PhysicsMaterial/
└── TODO.txt             Development checklist (Slovak)
Kampan/                  Game scenario and store screenshots
```

## Opening the project

1. Install **Unity 5.3** (5.3.5f1) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive). Newer versions can open it after an automatic upgrade.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/MainMenuScene.unity` and press Play.

The on-screen buttons are made for touch; in the editor you can click them with the mouse.

Comments, the game scenario (`Kampan/ScenárHry.txt`), and the TODO list are in Slovak.
