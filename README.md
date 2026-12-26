# Project Horizon

> **This project is now [Lanterns of Halewick](https://github.com/jiacheng-fu/lanterns-of-halewick).** The scripts below were moved there, and this repository is kept as a read-only archive.

A narrative exploration game built solo in **Unity / C#** — branching storyline, third-person traversal, and dialogue-driven progression. In development since August 2023.

This repository holds the **core gameplay scripts**. The full Unity project (scenes, art, animation controllers) lives outside version control for now; these are the systems that drive it.

## Systems

| Script | What it does |
| --- | --- |
| `DialogueManager.cs` | Coroutine-driven dialogue engine: typewriter text reveal synchronized to per-line voiceover audio, branching player-choice options that gate progression, NPC-facing camera transitions, and TextMeshPro rendering |
| `DialogueTrigger.cs` | Attaches dialogue sequences to world objects and fires them on player interaction |
| `ThirdPersonMovement.cs` | Character controller: movement, gravity, animation-state driving, and footstep VFX events |
| `goofyNPCMovement.cs` | NPC wander behavior on a timed rotation interval with animation and gravity handling |
| `HeartSystem1.cs` | Life system (3 starting, 5 max) driving an array of heart UI objects, with damage and heal hooks the dialogue engine can call |
| `endSceneTrigger.cs` | End-of-chapter scene transitions |
| `MainMenu.cs` | Menu navigation, scene loading, and quit handling |

## Related

A hackathon build that reused and reworked these systems under a 24-hour deadline lives in
[financial-quest-prototype](https://github.com/jiacheng-fu/financial-quest-prototype).

## Stack

Unity · C# · MonoBehaviour lifecycle · Coroutines · CharacterController · Animator · TextMeshPro · AudioSource
