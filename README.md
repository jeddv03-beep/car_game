# DRIFT SPEC — 3D Drift Simulator

Standalone Three.js browser drifting prototype. Includes a procedurally modeled S15-inspired RWD drift car, custom practice circuit, keyboard/touch controls, camera cycling, smoke, telemetry and drift scoring.

## Run
Serve this folder using a static web server; ES modules will not work reliably from file://. Three.js and the optional Google Fonts load from CDNs, so an internet connection is required.

## Controls
- W / Up: throttle
- S / Down: brake / reverse
- A / Left, D / Right: steering
- Space: handbrake
- Shift: clutch-kick boost
- C: cycle cameras
- R: reset car
- Escape: pause

## Vercel
Framework preset: Other. Build command: empty. Output directory: `.`. Install command: empty.

## Scope
This is an early playable prototype with custom arcade-sim vehicle dynamics and procedural geometry, not a production-grade vehicle simulator or licensed 3D asset. Advanced tire modeling, true volumetric smoke, tandem AI, replay recording, detailed cockpit, and engine audio remain future work.
