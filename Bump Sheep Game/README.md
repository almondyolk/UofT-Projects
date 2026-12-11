# Bump Sheep: Two-Player Game in C

## Project Overview

This project recreates **Bump Sheep**, a two-player strategy and timing game implemented in C for the DE1-SoC platform.

Players deploy sheep into four lanes, aiming to reach the opponent's side while preventing incoming sheep from scoring. The game incorporates a simplified one-dimensional physics engine, perfectly inelastic collisions governed by conservation of momentum, VGA graphics and PS/2 keyboard controls.

## Key Features

- **Physics Simulation:** Implemented sheep movement and collision mechanics using conservation of linear momentum.
- **VGA Graphics:** Developed sprite rendering, lane visualisations, spawn indicators, and end-game displays.
- **Keyboard Input:** Integrated PS/2 keyboard controls for two-player gameplay.
- **Game Logic:** Implemented timed gameplay, sheep deployment, collision handling, and score tracking.
- **Hardware Integration:** Designed for the DE1-SoC platform and compatible with the CPUlator simulator.

## Tools & Technologies

C, CPUlator, DE1-SoC, VGA graphics, PS/2 keyboard input.

## How to Run

1. Open [CPUlator — DE1-SoC (RV32)](https://cpulator.01xz.net/?sys=rv32-de1soc).
2. Open the **Editor** (`Ctrl + E`).
3. **Change the Language dropdown from `RV32` to `C`.**
4. Copy and paste the complete source code from `copy_for_cpulator.c` into the editor.
5. Click **Compile and Load (F5)**, then run the program.
6. Use the PS/2 keyboard interface to control the game.

### Player Controls

| Lane | Player 1 | Player 2 |
|---|---|---|
| Top | `1` | `0` |
| Second | `Q` | `O` |
| Third | `A` | `K` |
| Bottom | `Z` | `M` |
