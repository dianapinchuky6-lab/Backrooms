# Backrooms
Level 37: The Poolrooms — Interactive 3D WebGL Experience (Three.js, Web Audio API)
[![Three.js](https://img.shields.io/badge/Three.js-r160-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-2.0-red?style=for-the-badge&logo=webgl)](https://www.khronos.org/webgl/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/)

> An interactive, real-time 3D web experience inspired by **Backrooms Level 37 ("The Poolrooms")** and late 90s retro aesthetic (PSX / GoldSrc engine). Features infinite procedural level generation, dynamic water physics, real-time procedural sound synthesis, and high-performance optimization.

---

## Live Demo
**[Play the Live Demo on Vercel](https://backrooms-gray.vercel.app/)** 

---

## Overview
The project recreates the surreal and uncanny atmosphere of an endless, flooded subterranean bathhouse. As the player ascends the central spiral staircase, each floor introduces unique architectural anomalies, eerie ambient acoustics, and reactive water mechanics.

---

## Key Engineering & Gameplay Features

### Infinite Procedural Chunking Architecture
* **Sliding Window Memory Management:** Renders active floors around the player while automatically unloading and purging out-of-range chunks, preventing memory leaks and maintaining an infinite vertical ascent.
* **Deterministic Floor Anomalies:** Every floor introduces procedural variations based on mathematical modular cycles:
  * **Floor Multiples of 5:** *Quad Tunnel Abyss* — All four perimeter walls open into deep vaulted barrel tunnels featuring an **S-Curve (Smoothstep)** depth transition plunging from shallow water down to -2.8m.
  * **Anomaly 1:** *Pillar Forest* — A claustrophobic 12-column grid surrounding the pool deck.
  * **Anomaly 2:** *The Lone Duck* — An eerie, completely desolate room containing a single stationary entity.
  * **Anomaly 3:** *Colossal Monolith* — A towering, 3-meter tall rubber duck idol with custom cylindrical collision and deep sub-bass acoustic feedback.
  * **Anomaly 4:** *Sea of Rings* — The entire pool surface crowded with dozens of drifting inflatable pool floats.

### Interactive Water Physics & Object Pooling
* **Footstep Waves & Ripples:** Dynamically tracks player movement across water surfaces, spawning expanding wave rings.
* **Ballistic Splash Particles:** Physics-driven water droplet particle bursts triggered with every step.
* **Ceiling Drips:** Procedurally timed condensation drips that fall from upper openings, creating secondary water ripples and synchronized audio triggers.
* **Memory Optimization:** Uses the **Object Pooling** pattern for ripples, splashes, and drips to eliminate runtime garbage collection.

### Procedural Audio Engine (Web Audio API)
* **Zero External Audio Assets:** 100% synthesized in real time via the browser's native audio context:
  * Subtractive low-frequency sawtooth drone (50Hz hum) with dynamic low-pass filtering.
  * Procedural white noise buffers filtered through resonant bandpass filters for cascading waterfalls.
  * Dynamic footstep splash synthesis tailored to movement speed.
  * Frequency-ramped oscillators synthesizing interactive rubber duck squeaks and ceiling drop acoustics.

### Custom Kinematic Character Controller
* **Bulletproof Physics Math:** Custom polar coordinate calculation (`atan2`) for helical stair stepping, eliminating falling bugs between stair edges and floor slabs.
* **Multi-Radius Obstacle Collision:** Radial collision barriers for the central tiled column and perimeter columns.
* **Submerged Swimming Mechanics:** Seamless transition from walking in knee-deep water to swimming and floating in deep flooded tunnel shafts.

### 90s Retro Aesthetic & Performance Optimization
* **PSX / GoldSrc Visual Pipeline:** Low-resolution internal render buffer with nearest-neighbor texture filtering (`NearestFilter`) and CSS-based CRT scanlines and vignette.
* **Zero Garbage Collection Render Loop:** All vector transformations and distance calculations use pre-allocated variables and squared Euclidean distances, ensuring a rock-solid **60+ FPS**.
* **Pre-warmed Shader Pipeline:** Pre-caches geometry buffers and pre-compiles WebGL shaders on initialization (`renderer.compile`) to guarantee zero stutter during floor chunk transitions.

---

## Tech Stack

* **Language:** Vanilla JavaScript (ES6+ Modules), HTML5, CSS3.
* **3D Graphics Engine:** [Three.js](https://threejs.org/) (WebGL 2.0).
* **Asset Pipeline:** Asynchronous loading via `GLTFLoader` with automatic bounding-box normalization (`Box3`) and procedural fallback meshes.
* **Audio:** Native Web Audio API (Nodes, Oscillators, BiquadFilters).
* **Controls:** Pointer Lock API with custom velocity dampening.
* **Hosting:** Vercel (CI/CD via GitHub integration).

---

## Controls

| Key / Action | Function |
| :--- | :--- |
| **W, A, S, D** | Move / Wade through water |
| **Mouse** | Look around (Headlamp follows view) |
| **Space** | Jump / Swim up in deep flooded tunnels |
| **Left Click** | Lock mouse cursor & activate Web Audio API |

---

## Local Development Setup

Because the project loads external 3D models (`.glb`), modern browsers require it to run through a local web server (to comply with CORS policies):

1. **Clone the repository:**
   ```bash
   git https://github.com/dianapinchuky6-lab/Backrooms
   cd backrooms
2. **Start a local server:**
  ```bash
Using VS Code: Right-click index.html and choose "Open with Live Server".
npx serve .
Navigate to http://localhost:5500 (or the port shown in your terminal).
