# Chrono Crystal 🔴

**Wiki section: Features / Crystals**

---

The Chrono Crystal manages Minecraft's render distance and simulation distance. It's the most impactful Crystal for raw FPS — render distance is the single biggest driver of GPU and CPU load in Minecraft.

---

## What It Does

- Sets **render distance** (how many chunks are drawn) from the mod's config, not from Minecraft's own options
- Sets **simulation distance** (how many chunks run game logic) separately from render distance
- Applies both values **once when you join a world** — never during a session
- Gates **async lighting** and **enhanced chunk loading** features

---

## Why "Applied Once on World Join"?

In Minecraft 1.21.1, calling `getViewDistance().setValue()` — even with the exact same value — triggers a full chunk reload. If the mod called this every tick (as early versions did), you'd see chunks constantly reloading in the background.

The Chrono Crystal tracks the last-applied render and simulation distance. It only calls `setValue()` when the value actually changes, which happens in two situations:

1. When you first join a world
2. When you drag the Render Distance slider in the Reality Gauntlet config screen

Moving the slider from 10 to 11 causes one reload. Moving it back to 10 causes one more. That's the expected behavior — it matches what vanilla Minecraft does when you change render distance in its own settings.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Render Distance | 10 | Chunk radius to render (2–32). Lower = faster. |
| Simulation Distance | 8 | Chunk radius to tick game logic (2–32). |
| Enhanced Chunk Loading | On | Pre-queues adjacent chunks to reduce pop-in when moving fast. |
| Async Lighting | On | Routes lighting recalculations off the main thread. |

---

## Interaction with Auto-Tune

The Flux Crystal auto-tuner can reduce render distance if FPS drops severely. This is the **last** reduction it makes — after particles and AI distance have already been reduced. It steps down by 1 chunk at a time with a minimum of 4 chunks.

When FPS recovers, it restores render distance back toward your preset's baseline, 1 chunk at a time.

---

## Tips

- **On low-end hardware**, set render distance to 6 or lower and let the auto-tuner manage it from there
- **Simulation distance** can often be set lower than render distance — chunks beyond the sim distance still render but don't tick mobs, crops, or redstone. Useful for large viewing distance without the CPU cost
- **Enhanced Chunk Loading** is safe to leave on — it queues extra work but doesn't block anything
