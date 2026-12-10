# 🌋 Lava Rush

Lava Rush is a multiplayer survival and obstacle-course game developed using Roblox Studio and Luau.

Players must climb a volcanic arena while escaping continuously rising lava and attempting to reach the SafeZone before the round ends.

## Project Status

- Version: v0.1.0
- Development stage: First Playable Prototype
- Sprint: 01
- Platform: Roblox
- Language: Luau

## Features

- Procedural arena generation
- Frame-rate-independent lava movement
- Server-side player elimination
- Automatic round management
- Intermission and countdown systems
- Multiple-player victory conditions
- Lobby and controlled character spawning
- Responsive heads-up display
- Volcanic environmental effects
- Multiplayer and mobile compatibility testing

## Software Architecture

| Component | Responsibility |
|---|---|
| GameManager | Game initialization |
| GameConfig | Centralized configuration |
| MapManager | Procedural arena generation |
| LavaManager | Lava lifecycle and collision detection |
| RoundManager | Round and participant management |
| EnvironmentManager | Environmental presentation |
| HUDController | Client-side interface |

## Technologies

- Roblox Studio
- Luau
- Git
- Client-server architecture
- Event-driven programming
- Modular software architecture
- Finite state machine

## How to Run

1. Install Roblox Studio.
2. Clone or download the project repository.
3. Open the LavaRush.rbxl project file.
4. Press F5 to start a local playtest.
5. Use Server & Clients mode for multiplayer testing.

## Testing

Sprint 01 included 14 functional tests covering gameplay, HUD synchronization, multiplayer functionality, player elimination, victory conditions and mobile compatibility.

All 14 Day 06 tests passed according to the developer's local validation.

## Roadmap

- [x] Sprint 01 — Core gameplay and prototype
- [ ] Sprint 02 — Economy, rewards and data persistence
- [ ] Sprint 03 — Cosmetics, shop and monetization
- [ ] Sprint 04 — Public release and marketing

## Author

Mauricio — Software Engineering Student

## Development Objective

Build an entertaining multiplayer game while applying software engineering principles, improving game development skills and exploring sustainable monetization opportunities.