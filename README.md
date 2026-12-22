# horror-park-rules
Just a simple game(work-in-progress)
# Mistwood Park: Twenty Rules
This game is create by AI.
**Mistwood Park: Twenty Rules** is a browser-based, first-person 3D psychological horror survival game built with **Three.js**. Set inside a fog-shrouded park at midnight, it combines atmospheric exploration, rule-based deduction, dynamic survival events, full mobile multi-touch support, and an autonomous **Demo Mode**—all packed into a single, zero-dependency HTML file.

---

## Overview

Players wake up at the South Gate of an abandoned park governed by twenty conflicting night notices. With visibility reduced by cold moonlight and rolling fog, the goal is to explore **10 distinct landmarks**, collect scattered clues to unlock all **20 rules**, cross-reference contradictions to identify which rules are trustworthy or forged, and recover **3 key tokens**:

- **Brass Park Badge**
- **Faded Duty Key**
- **Dried White Rose**

Once all three tokens are gathered, a park-wide blackout triggers the final sequence at the North Gate, forcing players to distinguish the real escape path from a deceptive decoy before their sanity runs out.

---

## Key Features

- **10 Interconnected 3D Landmarks**: Explore the South Gate, Withered Central Plaza, Misty Lake & Broken Bridge, Abandoned Octagonal Gazebo, Derelict Playground, Old Restroom, Security Booth, Foggy Sculpture Garden, Abandoned Greenhouse, and North Gate Exit.
- **Spoiler-Free Deduction System**: All 20 rules are written in a uniform official notice format with no visual tells. Players use the in-game Rulebook to filter entries and manually tag each rule as `[Pending]`, `[Trusted]`, or `[Forged]`.
- **Mechanic-Driven Horror Events**:
  - **Red Light Gaze**: Turn off your flashlight and close your eyes until the light fades.
  - **Midnight Broadcast**: Take shelter inside the Abandoned Octagonal Gazebo.
  - **Dual Patrol Entities**: Distinguish the harmless blue-lantern guard from the hostile green-lantern anomaly.
  - **Landmark Hazards**: Avoid looking down at lake reflections, stay quiet near the playground swings, avoid lingering or shining light on restroom mirrors, keep your back turned in the sculpture garden, and navigate light-absorbing fog inside the greenhouse.
- **Autonomous Demo Mode (Auto-Play AI)**: Toggleable from both the title screen and the top HUD, the built-in AI uses waypoint pathfinding (BFS) to collect tokens and clues, auto-tags rules, and executes every survival countermeasure at `1x` or `2x` speed, with instant manual takeover at any time.
- **Cross-Platform Multi-Touch & Desktop Controls**:
  - **Desktop**: `WASD` / Arrow keys to move, Mouse to look, `Shift` to sprint, `C`/`Ctrl` to crouch, `F` for flashlight, `B` to close eyes, `E` to interact, and `R`/`Tab` to open the Rulebook.
  - **Mobile**: Independent `Pointer Events` multi-touch virtual joystick, swipe-to-look canvas layer, safe-area support, and responsive portrait/landscape HUD.
- **Multiple Endings**: Includes *Narrow Escape*, *Truth Beyond the Mist*, and *Lost in the Park* based on your exploration progress, rule deductions, and final choice.

---

## Technical Highlights

- **Single-File Architecture**: Runs directly in modern browsers without external textures, models, or audio assets.
- **Procedural Assets**: Surface textures are generated dynamically with the HTML5 Canvas API, and ambient drones, footsteps, and event cues are synthesized in real time via the **Web Audio API**.
- **Balanced Low-Light Rendering**: Uses `ACESFilmicToneMapping`, tuned moonlight fog (`#182430`), a high-reach flashlight, and subtle near-field fill lighting to preserve tension while keeping mobile screens readable.
- **6-Layer Event-Isolated UI**: Strictly separates the WebGL canvas, touch look pad, non-interactive VFX overlays (`pointer-events: none`), compact HUD/controls, scrollable modals, and title/ending screens to prevent layout overlap and input conflicts across screen sizes.