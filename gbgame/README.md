# Dinamo: Orbital Breach (`gbgame/`)

Canonical **GB Studio 4.2.0+** (`_release: "10"`) monochrome `160×144` micro-Metroidvania project for **Game Boy**, **Analogue Pocket**, and **Steam Deck / PC** (via [`desktop/`](../desktop)).

## Sector 1 Vertical Slice (4-Room Loop)

1. **`sector1/Docking Hangar` (`32×18`, `PLATFORM`):** Starting hub with Save Pod, Hangar Terminal, East Airlock to Blaster Armory, and an upper-right shortcut balcony with a one-way drop-through catwalk.
2. **`sector1/Blaster Armory` (`32×18`, `PLATFORM`):** Grants the **Pulse Blaster** (`B` to fire), guarded by a patrolling drone and a destructible Energy Gate blocking the Coolant Shaft.
3. **`sector1/Coolant Shaft` (`20×32`, `PLATFORM`):** Vertical climb housing the **Mag-Boots** upgrade (unlocks mid-air Double-Jump via `plat_extra_jumps = 1`) required to clear the upper shaft gap.
4. **`sector1/Loopback Airlock` (`20×18`, `PLATFORM`):** Houses a Save Pod and Core Beacon, looping directly back onto the Docking Hangar's upper balcony.

## Controls

| Input | Action |
| :--- | :--- |
| **D-Pad `←` / `→`** | Move & aim |
| **`A`** | Jump / Double-Jump (after collecting Mag-Boots) |
| **`↓` + `A`** | Drop through one-way platforms |
| **`B`** | Fire Pulse Blaster (after collecting in Blaster Armory) |
| **`Start`** | Ability Status Screen |

## Open & Build in GB Studio

```bash
open gbgame/GBGame.gbsproj
```

- **Game Boy / Desktop Runner:** Export as `.gb` ROM (`gbgame/build/rom/game.gb`) and run with `./desktop/build/dinamo-desktop gbgame/build/rom/game.gb`.
- **Analogue Pocket:** Export as `.pocket` directly from GB Studio.
