# Analog Override

**A top-down 2D puzzle game about a tiny wind-up toy robot.**
Every step, push and punch unwinds its spring, so plan your route before the power runs out.

> 🎓 Student team project: final project of the Game Development & Design program at the Open University of Israel.

🎬 [Trailer](https://youtu.be/mjt1cEVQUyk) · 🎮 [Gameplay video](https://youtu.be/f0huKOTRS2k)

---

## About the Game
You play a wind-up toy robot crossing the rooms of a house. Energy is the only resource: walking, pushing furniture, punching switches and stretching up to reach high objects all drain the spring. Charging stations rewind it, but each one has limited charges. When the spring runs out, the level resets. No lives, no score, just another attempt.

**Levels:** Tutorial → Attic → Bedroom

**Controls:** `WASD` move / turn · `Mouse click` punch · `Hold Space` stretch up · `Esc` pause

## Tech Stack
- **Unity 6** (6000.3) · **C#** · Universal Render Pipeline (URP)
- New **Input System** · **Cinemachine 3** · **Tilemap** (multi-layer height levels)
- **2D Animation** · Aseprite & PSD importers

## Code Highlights
- **Grid system:** tile-based movement with height levels, collision and terrain friction (`GridManager`, `GridEntity`)
- **Interface-driven interactions:** `IGridOccupant`, `IInteractable`, `IAttackable`, `ISaveable` keep entities (doors, fences, Roombas, lamps) decoupled from the player
- **Energy system:** a single spring resource with per-action costs (`SpringManager`)
- **Level reset:** room snapshots restore every object to its original state on death or restart (`RoomSnapshot`)
- **Gameplay event logging:** deaths, resets and other gameplay events (`AnalyticsLogger`)

## My Role: Tsah Elbaz
**Project Manager · Game Designer · Programmer**
- **Core gameplay:** grid-based robot movement and the spring energy system
- **Mechanics & interactions:** keys and doors, wall switches and timed doors, object interactions, camera zoom in/out
- **Level design & implementation:** Tutorial, Attic and Bedroom levels, room mapping
- **UI & game flow:** main and pause menus, scene navigation
- **Polish & release:** animations, bug fixing and the final iteration
- **Project management:** planning and milestones; Git workflow with feature branches merged into `main` per milestone

## Team
| Name | Role |
|---|---|
| Tsah Elbaz | Project Management, Game Design, Programming |
| Ohad Layani | Programming |
| Guy Munk | Level Design |
| Adir Ohana | Level Design, Music & Sound |
| Refael Groisman | Art & UI |

Original team repository: [OhadLayani/Analog-Override](https://github.com/OhadLayani/Analog-Override)

## Running the Project
Open the project folder in **Unity 6000.3.21f1** (or a compatible Unity 6 version) and start from the `MainMenu` scene.
