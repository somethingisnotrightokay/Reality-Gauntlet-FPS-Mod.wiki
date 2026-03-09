# Flux Crystal & Auto-Tune 🟡

**Wiki section: Features / Crystals**

---

The Flux Crystal is the brain of Reality Gauntlet. It monitors your FPS using a rolling average, classifies your hardware on startup, and automatically adjusts settings to keep your game at your target FPS — tightening or loosening performance settings as conditions change.

---

## Auto-Tune: How It Works

### Startup (Hardware Classification)

When you first join a world, the auto-tuner:

1. Reads CPU core count, total RAM, and GPU model from `SystemDetector`
2. Classifies your hardware as **LOW**, **MID**, or **HIGH** tier
3. If your current preset doesn't match the suggested tier, it applies the right one
4. If Iris shaders are active, it applies an additional shader budget reduction:
   - Render distance −2 chunks
   - Particle density −30%
   - AI distance −8 blocks

### Live Tuning (Every ~5 Seconds)

After the first 5 FPS samples are collected, the tuner runs every evaluation cycle:

```
Rolling average FPS window: 5 samples

If avgFPS < targetFPS × 0.80:   → degrade one step
If avgFPS > targetFPS × 1.20:   → restore one step
Otherwise:                       → do nothing
```

**Degrade order** (least to most impactful):
1. Reduce particle density by 10%
2. Reduce AI distance by 8 blocks
3. Reduce render distance by 1 chunk

**Restore order** (most to least impactful, reversed):
1. Restore render distance by 1 chunk (toward preset baseline)
2. Restore AI distance by 8 blocks (toward preset baseline)
3. Restore particle density by 10% (toward preset baseline)

Restored values never exceed the preset's baseline — Auto-Tune won't set render distance higher than what the active preset specifies.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Auto-Tune Enabled | On | Enable the live FPS auto-tuner |
| Performance Mode | balanced | Active preset: `low_end`, `balanced`, `ultra`, `custom` |
| Target FPS | 60 | The FPS the tuner aims for |
| Aggressiveness (1–10) | 5 | How quickly the tuner reacts to FPS changes |

---

## Performance Mode vs. Auto-Tune

These are separate concepts:

- **Performance Mode** is the preset — it sets the baseline values for render distance, particles, AI distance
- **Auto-Tune** adjusts values *around* that baseline live to maintain target FPS

If **Custom** mode is selected, Auto-Tune stops adjusting anything and leaves all settings exactly as you set them.

---

## Cycle Mode

The **Cycle Mode** button in the config screen and on the preset bar cycles through:
`low_end → balanced → ultra → low_end → ...`

A confirmation message is sent to your chat bar showing the new mode. Useful for quickly shifting performance when you know you're entering a heavy area.

---

## Tips

- Set **Target FPS** to your monitor's refresh rate, not higher. Running at 144 target on a 60 Hz monitor wastes resources
- **Aggressiveness** controls how sensitive the tuner is to FPS swings. At 10, it reacts quickly but may over-correct. At 1, it's conservative. Default 5 works well for most players
- If you want a stable experience without any setting changes mid-session, switch to **Custom** mode and tune manually
- Auto-Tune does **not** run when mode is `custom` — this is intentional so power users have full control
