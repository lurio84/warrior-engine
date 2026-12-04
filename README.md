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
| efsw | File watcher for hot-reloading shaders and the atlas |
| nlohmann/json | Atlas, tilemap and config parsing |
| miniaudio | Audio |

All dependencies are fetched by CMake (`FetchContent`).

## Build

```bash
cmake -S . -B build
cmake --build build --config Release
```

## Layout

- `core/`: renderer, tilemap, camera, input, audio, save/load, debug UI
- `systems/`: gameplay systems (drills, conveyors, machines, items, player, combat, enemy waves)
- `engine_config.json`: tunable game parameters
- `GDD.md`, `ENGINE_STATE.md`, `SYSTEMS_REGISTRY.md`: design document and development notes (in Spanish)
