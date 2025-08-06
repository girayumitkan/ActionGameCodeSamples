# Unity Mobile Game – Code Samples

This repository contains the complete source code of a hyper-casual mobile game built with Unity. The project is centered around **infinite wave combat**, **tactical AI**, **player upgrades**, and **performance optimization**.

## Highlights of the Code

### 1. Tactical Enemy AI
- Enemies occupy predefined positions and dynamically fallback if blocked.
- Uses Unity NavMesh for pathfinding and strategic positioning.
- AI logic separates movement, animation, and attack behavior for clean control.

### 2. Infinite Wave System
- Waves scale exponentially in difficulty and enemy count.
- Wave logic is modular and easily tunable via ScriptableObjects.

### 3. Upgrade & Market System
- Permanent upgrades for player health, damage, armor, and ammo capacity.
- Includes a spin-wheel reward mechanism and market screen.
- All upgrades persist using PlayerPrefs.

### 4. UI & Game Feedback
- Modular UI controllers for ammo, wave info, health bars.
- UI shake, sound, and visual effects for feedback and engagement.

### 5. Performance Optimization
- Object pooling for enemies and VFX.
- Minimal use of Update; GC-friendly patterns.
- Mobile-ready: tested and optimized for low-end devices.

## Why I'm Proud of This Code
This code represents a full-cycle game system built from scratch with attention to **scalability**, **maintainability**, and **player experience**. The enemy positioning system alone challenged me to go beyond traditional AI and apply tactical logic. I followed clean architecture principles and optimized for mobile performance, which reflects both technical skill and real-world application.

---

Feel free to explore the code, systems, and structure across the different modules.
