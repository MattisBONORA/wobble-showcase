<p align="center">
  <img src="media/wobble.gif" alt="Wobble gameplay" width="640">
</p>

<h1 align="center">Wobble</h1>

<p align="center">
  <b>A physics-based 3D climbing game: climb a Jenga-like tower to the star on top without knocking it over,<br>while a sniper on a construction crane tries to stop you.</b>
</p>

<p align="center">
  <img alt="three.js" src="https://img.shields.io/badge/three.js-r186-black">
  <img alt="Rapier" src="https://img.shields.io/badge/physics-Rapier-orange">
  <img alt="Godot" src="https://img.shields.io/badge/port-Godot%204-478cbf">
  <img alt="status" src="https://img.shields.io/badge/status-in%20development-yellow">
</p>

> This is a **showcase** repository. The full source code is private while the game is being prepared for release. **Code access is available on request** (mattis.bonora@insa-lyon.fr).

---

## The game

You play **Pip**, a small bean-shaped climber. Every tower is generated procedurally from a name (*Jenga* sections, *Kapla* stacks, spirals…). To reach the star you can pull blocks out, shift them, place them higher or rotate them, but every move changes how the tower holds together: push too far and it collapses.

| | |
|---|---|
| ![Main menu](media/menu.jpg) | ![Climbing the tower](media/climb.jpg) |
| **Main menu**: solo, against an AI sniper, training, or 1v1 online | **Climbing**: every block is a rigid body, the tower really can fall |
| ![Duel mode](media/duel.jpg) | ![The tower](media/tower.jpg) |
| **Duel**: a runner against a sniper on the crane | **Procedural towers**: each tower name gives a different tower |

### Game modes
- **Solo**: climb at your own pace.
- **Against the AI**: a sniper on the crane shoots at you; you can break the crane's counterweights to slow it down.
- **Online duel**: 1v1 peer-to-peer (WebRTC) in the web prototype; up to 1 sniper against 3 runners in the Godot version.
- **Creative mode** (Godot version): tower editor with live physics simulation and shareable codes.

## Technical highlights

**Real-time rigid-body physics on hundreds of blocks.** A tower has 250 to 400 blocks, all simulated with [Rapier](https://rapier.rs). To target 60 fps on a laptop integrated GPU (Radeon 840M), only blocks close to the player are simulated; the rest are frozen and wake up as soon as Pip comes near or the tower starts moving. The wake/freeze thresholds use hysteresis so blocks don't flicker between states at the boundary.

**Draw-call batching.** Drawn one by one (plus outline and shadow), the blocks cost about 900 draw calls per frame in the overview: the CPU was the bottleneck, not the GPU. Blocks sharing a material are now drawn in a single call (`THREE.BatchedMesh`), and so are all their outlines.

**Stylized rendering.** Cartoon look with ink outlines computed in a custom vertex shader: the outline keeps a minimum on-screen thickness at any distance (so it doesn't shimmer far away) and fades with depth. Post-processing pipeline with ambient occlusion, tone mapping and color grading, plus an **adaptive quality** system that switches rendering tiers without recompiling shaders mid-game.

**Procedural generation.** Towers are built from a seed (the tower's name) by combining section families (Jenga, Kapla, spirals, overhangs), with 8 block materials (wood, varnished wood, stone, foam, rotten wood, bolted steel…) that differ in density, friction and behavior.

**Sound without audio files.** All sound effects and music are synthesized at runtime with the Web Audio API.

**Automated tests.** Regression tests drive the real game in headless Chrome (Playwright, Python): physics, camera collisions, rendering tiers, online duel, crafting… about 20 test scripts.

## Architecture (web prototype)

```
src/
├── gen.js      procedural tower generation and block materials
├── phys.js     physics (Rapier): blocks, anchors, freezing of distant blocks
├── main.js     player, climbing, camera, tools, UI, main loop
├── batch.js    batched drawing of blocks and outlines
├── render.js   final image: adaptive quality, AO, tone mapping
├── art.js      3D models, procedural textures, characters, scenery, crane
├── duel.js     runner vs sniper: crane, bullets, sniper AI
├── net.js      online duel (PeerJS / WebRTC)
├── audio.js    synthesized sounds and music
└── craft.js, loot.js, fauna.js   gadgets, pickups, seagull and easter eggs
test/           Playwright regression tests (Python)
```

## Timeline

| Date | Milestone |
|---|---|
| Nov. 2026 | Web prototype (three.js + Rapier), versions 1.0 → 1.12: rendering, sniper duel, wind, explosions, performance work |
| Nov. 2026 | Decision to port the game to **Godot 4** for a desktop release |
| Dec. 2026 | Godot version: online lobby with friends, creative mode and tower editor, shop, crash watchdog |

## Next steps
- Animated 3D characters and objects (glTF).
- Dedicated matchmaking server for reliable online play.
- Public playtest build.

## About

Made by **Mattis Bonora**, computer science engineering student at INSA Lyon. Game design, art direction and playtesting are mine; development was done with an AI coding assistant.

© 2026 Mattis Bonora. All rights reserved. This repository only contains images and documentation.
