# Warrior Engine

A custom C++20 engine for *The Warrior's Way*, a prototype factory-survival game: you mine resources, build an automated production line, and forge the gear you need to survive periodic enemy waves.

The full loop runs end to end: drill → conveyor → forge → conveyor → chest → crafting → combat against waves.

**Status:** paused. Archived as a reference.

## Stack

| Library | Use |
|---|---|
| SDL2 | Window, input, GL context |
| OpenGL 4.5 (GLAD) | Rendering |
| EnTT | Entity-component-system |
| GLM | Math |
| stb_image | Texture atlas loading |
| efsw | File watcher (hot-reload hook; currently only logs changes) |
| Dear ImGui | Debug UI |
| ENet | Networking (reliable UDP) |
| nlohmann/json | Atlas, tilemap and config parsing |
| miniaudio | Audio |

All dependencies are fetched by CMake (`FetchContent`).

## Build

Not maintained, and not buildable from a fresh clone as is: the build was only set up on Linux (ENet is compiled from its Unix sources), the texture atlas is gitignored and must be generated first, and the post-build step copies a `game/` folder that is not in the repo.

```bash
python3 tools/build_atlas.py
cmake -S . -B build
cmake --build build --config Release
```

## Layout

- `core/`: renderer, tilemap, camera, input, audio, save/load, debug UI
- `systems/`: gameplay systems (drills, conveyors, machines, items, player, combat, enemy waves)
- `engine_config.json`: tunable game parameters
- `GDD.md`, `ENGINE_STATE.md`, `SYSTEMS_REGISTRY.md`: design document and development notes (in Spanish); `CLAUDE.md` holds the instructions used for AI-assisted development
