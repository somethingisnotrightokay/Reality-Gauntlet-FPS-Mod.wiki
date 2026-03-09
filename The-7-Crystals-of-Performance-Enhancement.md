# The Seven Crystals

**Wiki section: Features**

---

Reality Gauntlet's features are organized into seven **Crystals** — self-contained subsystems that each handle a different part of Minecraft's performance. They all run simultaneously and are individually configurable.

---

| Crystal | Color | Handles | Key Feature |
|---------|-------|---------|-------------|
| [Chrono Crystal](06-chrono-crystal) | 🔴 Red | Render & simulation distance | Applied once on world join — never mid-session |
| [Void Crystal](07-void-crystal) | 🟣 Purple | Entity AI pathfinding | Mobs beyond range skip AI ticks entirely |
| [Core Crystal](08-core-crystal) | 🔵 Blue | Memory management | Saves 200–400 MB RAM via deduplication |
| [Aether Crystal](09-aether-crystal) | 🟢 Green | Particles, redstone, weather | Dream Mode kills all of it at once |
| [Flux Crystal](10-flux-crystal) | 🟡 Yellow | Live auto-tuning | Degrades and restores settings to hold target FPS |
| [Prisma Crystal](11-prisma-crystal) | 🟠 Orange | FPS HUD overlay | Configurable position, color, warning threshold |
| [Echo Crystal](12-echo-crystal) | ⚪ White | Debug tools | Entity count, frame time, heap stats |

---

## How They Work Together

Each Crystal is independent but they're all coordinated by the **Flux Crystal** auto-tuner. When FPS drops:

1. **Aether Crystal** reduces particles first (cheapest change, least visual impact)
2. **Void Crystal** reduces AI distance next (moderate CPU saving)
3. **Chrono Crystal** reduces render distance last (biggest impact, most noticeable)

When FPS recovers above target, the process reverses in the same order.

---

## Enabling and Disabling Crystals

Every Crystal's features can be toggled individually from the config screen. If you want only some of Reality Gauntlet's optimizations, you can disable the rest without uninstalling the mod.

See the [Full Settings Reference](14-config-reference) for every toggle.
