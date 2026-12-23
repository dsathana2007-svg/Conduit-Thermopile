# Conduit Thermopile

A dark sci-fi five-level browser game about restoring a collapsed futuristic energy network. Match thermoelectric parts, rotate conduit pipes, balance thermal zones, repair live power grid faults, and restart the reactor.

## Missions

| Level | Mission | Objective | Time Limit |
| --- | --- | --- | --- |
| 1 | Energy match | Match thermoelectric parts & materials to clues (at least 7 of 10) | 90s |
| 2 | Conduit connector | Rotate & mend SVG conduit tiles to link source to station (2 grids) | 120s |
| 3 | Thermal balancer | Hold all 3 thermal zones in their green bands for 15s without overheating | 90s |
| 4 | Power grid rescue | Tap 1/2/3-tap faults to fix 12 before repair cells run out | 60s |
| 5 | Ultimate thermopile | Boss sequence: clear all 4 systems back-to-back to restart the reactor | 210s |

## Scoring & Progression

- Completing a mission unlocks the next level and updates your **local top-5 leaderboard** (`localStorage`).
- **End Bonus:** `ceil(timeLeft) × 10 + accuracy × 5` on completion.
- **Accuracy:** `round(100 × hits / max(1, hits + misses))`.

## Features

- Self-contained single-file HTML5/CSS/JS game (no build step or dependencies)
- Procedural **Web Audio API** sound effects with persistent **Sound on/off** toggle
- Animated energy wires, fault pulses, and reactor core win celebration
- **Reduced motion** support via `prefers-reduced-motion: reduce`
- Pause, resume, restart, and quit controls inside every mission
- Mobile-friendly layout with `viewport-fit=cover` safe-area support

## Run Locally

Open `index.html` directly in any modern web browser.
