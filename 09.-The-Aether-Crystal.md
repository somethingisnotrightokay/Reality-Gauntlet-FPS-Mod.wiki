# Aether Crystal 🟢

**Wiki section: Features / Crystals**

---

The Aether Crystal reduces overhead from particles, distant redstone, and weather rendering. These are often overlooked performance sinks — a large mob farm or an active nether portal can spawn hundreds of particles per second.

---

## What It Does

### Particle Throttle
Reduces the number of particles spawned per tick based on the Particle Density setting. At 50% density, roughly half of particle spawn calls are silently dropped. At 0%, no particles render at all.

Particle throttle only reduces particle count — it doesn't change which particles spawn or where. The ones that do render look normal.

### Distant Redstone Skip
Redstone blocks beyond the **Redstone Cutoff Distance** skip their update tick. This matters in worlds with large redstone contraptions — even inactive-looking redstone causes tick overhead when chunks are loaded.

> ⚠️ Only skips redstone **beyond** the cutoff. Redstone within range ticks normally. Farms within your cutoff distance are unaffected.

### Dream Mode
Dream Mode is an emergency performance option. When enabled, it suppresses:
- All particle rendering (any density setting is ignored)
- Rain and snow rendering
- Weather sound effects

Use this on severely underpowered hardware or when you need maximum FPS for a specific task.

### Scheduled Task Batching
Groups world tick tasks that arrive in the same tick into batches rather than processing them one-by-one. Small optimization, always on.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Particle Throttle | On | Enable particle density reduction |
| Particle Density % | 80 | 100 = full vanilla, 0 = no particles |
| Skip Distant Redstone | On | Skip redstone updates beyond cutoff |
| Redstone Cutoff Distance | 48 blocks | Redstone beyond this range skips updates |
| Dream Mode | Off | Suppress all particles, rain, and snow |
| Scheduled Task Batching | On | Batch same-tick world tasks |

---

## Interaction with Auto-Tune

Particle density is the **first** thing the auto-tuner reduces when FPS drops below target. It steps down by 10% at a time. When FPS recovers, it restores density back toward the preset's baseline.

---

## Tips

- Particle density 40–60% is imperceptible during normal gameplay. Go lower only if you're genuinely CPU/GPU-bound
- The redstone cutoff default of 48 blocks is conservative — you can raise this safely unless you're running a farm that depends on distant redstone updates
- Dream Mode is not permanent — it's a toggle. Enable it when you need max FPS, disable it when you don't
