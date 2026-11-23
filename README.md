# COMP 590 Escape Room

A VR escape room game built in Unity for COMP 590 (Assignment 6).

**Team:** Grace, Lucy, Lauren, Julianne

**Demo video:** https://studio.youtube.com/video/I5G2H18pYtc/edit

## Game Overview

**Honk Twice** is a VR escape room where the player must find their way out through a series of three puzzles. The experience is built around attention and listening: the final puzzle asks the player to match cars by how they look *and* how they sound, echoing the focus needed to safely cross a busy street.

### Puzzles

The puzzles are completed in order, and each one unlocks the next.

1. **Puzzle 1: Find the Key.** The player explores the environment to locate a hidden key and picks it up.
2. **Puzzle 2: Use the Key to Open the Chest.** The player brings the key to the chest and uses it to unlock and open it, revealing the next challenge.
3. **Puzzle 3: Matching Grid.** The player is presented with a grid of face-down cards. Selecting a card flips it so the player can compare it against other cars. Finding a matching pair locks both cards in place; a mismatch flips them back and costs an attempt. Remaining attempts are tracked as the player plays.

### Win / Lose Conditions

- **Win:** Matching every pair in the grid completes the final puzzle and displays a **"You Escaped"** UI message.
- **Lose:** Running out of attempts on the matching grid means the player has failed and must try again.

### Movement

Continuous movement using the controller thumbstick

### Particle System and Custom Shaders

No Custom Shaders or Particle Systems

### Presence (Beyond Visuals)

Our original design centered on audio: each car in the matching grid was meant to have its own honk sound, and the player would match cars by how they sound as well as how they look, using spatial audio to create the feeling of standing in a busy street. We were not able to implement audio in this build, so the game currently provides visual feedback only (card flips, matched cards locking in place, and the "You Escaped" message). [If you added any other non-visual feedback, such as controller haptics, describe it here.]

### Known Limitations / Future Work

- **Audio:** Honk sounds, spatial audio, and sound-based matching were part of our original pitch but are not implemented. This is the most significant gap between our final build and our initial vision.
- **Car escape:** We originally planned for the player to escape by getting into a car at the end of the game. We ran out of time, so the ending is currently a simple **"You Escaped"** UI message shown when the final puzzle is solved.
- **With more time** we would add audio, the car escape sequence, the street environment, and additional levels.

## Outside Resources

- Meta XR All-in-One SDK
- Unity XR packages (Input System, URP)
- Adventure demo kit by Hunter Arc Studio from the Unity Asset Store
- Simple Low Poly Keys by 3Digitalis from the Unity Asset Store
- Yughues Free Sand Materials by Nobiax/Yughus from the Unity Asset Store
- https://www.youtube.com/watch?v=naleCT1D684 - How To Create Night Lighting In Unity URP | Step by Step Tutorial | Unity 6 | Realistic Lighting |
- https://www.youtube.com/watch?v=VCi_ts5Ubwk - 🗺 Fast HDRI Sky Unity URP - How To Make - Quick Tip
- Game end screen logic generated and guided by Claude

## Requirements

- **Unity 6000.3.26f1** (exact version, install via Unity Hub). Do not click "Upgrade" if Unity prompts you.
- Unity modules: **Android Build Support**, including **OpenJDK** and **Android SDK & NDK Tools**
- **Git** and **Git LFS**
  ```bash
  brew install git-lfs
  git lfs install
  ```
  Install Git LFS *before* cloning, or binary assets (audio, models, textures) will be broken pointer files.
- Render pipeline: Universal Render Pipeline (URP)
- Target: Meta Quest (Android), tested in the editor with the Meta XR Simulator

## Setup

1. Clone the repo (after installing Git LFS).
2. Open the project folder in Unity Hub with Unity 6000.3.26f1.
3. Wait for the first import. It can take several minutes.
4. Open **File > Build Profiles**, select the **Meta Quest** profile, and click **Switch Platform** if it is not already active.
5. Open the main scene in `Assets/Scenes/` and press Play with the Meta XR Simulator.
6. Confirm there are no pink materials or console errors before making changes.

If the simulator does not launch: **Edit > Project Settings > XR Plug-in Management**, open the Windows/Mac/Linux Standalone tab, and make sure **OpenXR** is checked.

## Building

- Use **File > Build Profiles > Build** (not Build and Run) to produce an `.apk` without a headset.
- Save builds **outside the project folder**. Build output is git-ignored and should never be committed.
- Share APKs through a GitHub Release or a drive link.

## Team Workflow

- Pull before starting work, push when you finish a task.
- Use a branch per feature or puzzle (e.g. `feature/puzzle-1`) and merge via pull request.
- Prefer one prefab or scene per puzzle to avoid scene merge conflicts. Tell the group before editing the main scene.
- Always commit `.meta` files with their assets. Move or delete assets inside the Unity Editor only.
- Do not commit `Library/`, `Temp/`, `Logs/`, `UserSettings/`, build folders, or `.DS_Store`.
