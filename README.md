# Dodge the Creeps (Godot 2D)

A 2D survival arcade game built in **Godot Engine** (GDScript) based on the classic *Dodge the Creeps* architecture, complete with player movement, animated mob spawning, HUD score tracking, and Android APK export configuration (`export_presets.cfg`, `dodge_creepers.apk`).

---

## Features

- **Real-Time Mob Spawning**: Enemies spawn along a perimeter `Path2D` with randomized angles and speeds.
- **HUD & Game Loop**: Start screen, live score counter, and Game Over flow (`hud.gd`, `hud.tscn`).
- **Mobile Export**: Configured Android export preset (`export_presets.cfg`).

---

## Tech Stack

- **Engine**: Godot 4
- **Language**: GDScript

---

## How to Run

1. Open `project.godot` in **Godot 4**.
2. Press **F5** (or click **Run Project**) to play.

---

## What I Built & Learned

- Implemented Godot's signal-driven scene architecture (`Main`, `Player`, `Mob`, `HUD`), 2D collision layers, and Android APK export pipeline.

---

## License

MIT License — see [LICENSE](LICENSE).
