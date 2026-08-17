# OpenMoHAA compass HUD

Custom compass overlay for [OpenMoHAA](https://github.com/openmoh/openmohaa). Work in progress.

Replaces stock `hud_compass` (128×128, top-left). Same layer idea as the original: rotating dial, static player needle, objective markers.

Requires your own copy of the game. This repo is **only** the HUD overlay — no Pak files or game binaries.

## Install (loose files)

Copy into `main/` of the game **or** `%APPDATA%\openmohaa\main\` (Roaming is loaded first):

```
ui/hud_compass.urc
textures/radar/backgr.tga
textures/radar/ring.tga
textures/radar/needle.tga
textures/radar/balls.tga
```

URC changes need a **full game restart**. `vid_restart` does not reload this menu.

Stock textures still used from the game Pak (leave them in place):

- `textures/hud/compasspain` / `compasspainblank` — damage flash
- `textures/hud/compassobjarrow` — objective pointer

## Layers (bottom → top)

| Layer | File | Motion |
| --- | --- | --- |
| Grid | `textures/radar/backgr` | Rotates with yaw (`playerstat 16`, `statbar compass`) |
| Damage | stock `compasspain` | Heading spinner (`playerstat 29`) |
| Objective arrow | stock `compassobjarrow` | Spinner (`playerstat 19`) |
| Objective balls | `textures/radar/balls` | Rotators (`playerstat 17` / `18`) |
| Needle | `textures/radar/needle` | Static (player always up) |
| Ring N/E/S/W | `textures/radar/ring` | Rotates with yaw (`playerstat 16`) |

Source PNGs are in `src/png/` if you want to re-export TGAs (power-of-two, 32-bit).

## Related

- [mohaa-health-hud](https://github.com/Slimbips/mohaa-health-hud)
- [mohaa-score-hud](https://github.com/Slimbips/mohaa-score-hud)
