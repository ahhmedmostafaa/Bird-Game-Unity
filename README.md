# Bird Game — Flappy Bird Clone (Unity)

A 2D side-scrolling game built in Unity, inspired by Flappy Bird: tap to flap and navigate the bird through a continuous stream of moving pipes without colliding.

## Gameplay Demo

https://github.com/user-attachments/assets/92a8c1e2-52c3-41ea-ac56-ca7ab7b9a7e8

## Gameplay & Scripts

| Script | Responsibility |
|---|---|
| `BirdScript.cs` | Handles bird physics — applies upward velocity on Space key press, detects collisions to trigger game over |
| `PipeSpawnScript.cs` | Spawns new pipe obstacles at a fixed interval, at randomized vertical positions |
| `PipeMoveScript.cs` | Moves pipes leftward each frame and destroys them once off-screen |
| `PipeMiddleScript.cs` | Detects when the bird passes through a pipe gap and increments the score |
| `LogicScript.cs` | Manages score display, game-over screen, restart, and quit |
| `Timer.cs` | Tracks and displays elapsed survival time (MM:SS) |
| `MainmenuScript.cs` | Handles main menu navigation (Play / Exit) |

## Tech Stack
- Unity Engine
- C#
- Unity 2D Physics (Rigidbody2D, Collider2D triggers)
- TextMesh Pro (UI text rendering)

## How to Run
1. Install [Unity Hub](https://unity.com/download) and a compatible Unity Editor version
2. Open this folder as a Unity project (`Assets/`, `ProjectSettings/`, `Packages/` must be in the project root)
3. Open the main scene from the Unity Editor and press **Play**
4. Press **Space** to flap and keep the bird airborne

## Note
This repository contains the Unity **project source** (scripts, scenes, settings) — not a compiled build. Unity-generated folders (`Library/`, `Temp/`, `obj/`) are intentionally excluded, as they're regenerated automatically when the project is opened in the Unity Editor.
