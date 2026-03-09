# In-Game Config Screen

**Wiki section: Configuration**

---

## Opening the Screen

**ModMenu → Reality Gauntlet → Settings**

Requires [ModMenu 11+](https://modrinth.com/mod/modmenu) and [Cloth Config 15+](https://modrinth.com/mod/cloth-config). If either is missing, Reality Gauntlet will still work — you just won't have the GUI. Edit `.minecraft/config/reality-gauntlet.json` directly instead.

---

## Screen Layout

```
┌──────────────────────────────────────────────────────┐
│  Reality Gauntlet  |  v1.0           [XX FPS]        │  ← Header
├─────────┬────────────────────────────────────────────┤
│ [Mode]  │  [Low]  [Balanced]  [Ultra]  [Cycle Mode]  │  ← Preset bar
├─────────┼────────────────────────────────────────────┤
│Overview │                                            │
│Rendering│         Content area                       │  ← Nav + Content
│Entities │       (settings for active tab)            │
│Memory   │                                            │
│Performa.│                                            │
│Dyn. FPS │                                            │
│Stutter  │                                            │
│Compat   │                                            │
│HUD/Debug│                                            │
├─────────┴──────────────────[ Reset Page ]  [ Done ]  │  ← Footer
└──────────────────────────────────────────────────────┘
```

---

## The Preset Bar

Four buttons at the top apply full presets instantly:

- **Low** — applies Low-End preset values
- **Balanced** — applies Balanced preset values
- **Ultra** — applies Ultra preset values
- **Cycle Mode** — cycles through Low → Balanced → Ultra → Low, shows confirmation in chat

---

## The Nine Tabs

### Overview
Read-only hardware and status summary. Shows:
- CPU cores, system RAM, JVM heap max
- Detected GPU name and hardware tier
- Render stack summary (Sodium/Iris/vanilla)
- Active shader pack name
- Distant Horizons version (if installed)
- On/Off status for all major features

### Rendering
Controls for the Chrono Crystal:
- Render Distance slider (2–32)
- Simulation Distance slider (2–32)
- Enhanced Chunk Loading toggle
- Async Lighting toggle
- Leaf Face Culling toggle
- Block Entity Culling toggle + distance slider
- Entity Camera Culling toggle

### Entities
Controls for the Void Crystal:
- Skip Distant AI toggle
- AI Distance slider (8–128 blocks)
- Entity Cap slider (0–1000, 0 = disabled)
- Entity Camera Culling toggle
- Block Entity Culling toggle + distance slider

### Memory
Controls for the Core Crystal:
- GC Interval slider (0–300 seconds)
- Memory Leak Fixes toggle
- BlockState Deduplication toggle
- Lazy Block Entities toggle
- GPU Leak Fix toggle
- Avoid Redundant FB Switch toggle

### Performance
Controls for the Aether and Flux Crystals:
- Auto-Tune Enabled toggle
- Target FPS slider (15–240)
- Auto-Tune Aggressiveness slider (1–10)
- Particle Throttle toggle
- Particle Density % slider (0–100)
- Dream Mode toggle
- Skip Distant Redstone toggle
- Redstone Cutoff Distance slider (16–128 blocks)
- Fast Math toggle

### Dynamic FPS
- Dynamic FPS Enabled toggle
- Unfocused FPS Cap slider (1–60)
- Pause When Minimized toggle
- Reduce Volume When Unfocused toggle
- Unfocused Volume % slider (0–100)

### Stutter
- Remove Thread.yield() toggle
- Render Thread Priority Boost toggle
- Limit Chunk Gen Threads toggle
- Max Chunk Gen Threads slider (0–16, 0 = auto)
- Smooth Boot toggle

### Compat
- DH Status info row (shows Distant Horizons version if installed)
- DH Compatibility toggle
- DH Vanilla Render Distance slider (2–12)
- Iris Present info row
- Shaders Active info row
- Shader Auto Preset toggle

### HUD/Debug
Controls for the Prisma and Echo Crystals:
- Show FPS HUD toggle
- HUD Position cycle button (Top-Left / Top-Right / Bottom-Left / Bottom-Right)
- FPS Warning Flash toggle
- Warning Threshold FPS slider (10–120)
- Debug Mode toggle
- Dream Mode toggle
- Verbose Logging toggle

---

## Saving

Changes save automatically as you interact with sliders and toggles. You don't need to click Done to save — Done just closes the screen.

**Reset Page** restores only the currently visible tab's settings to their preset defaults.

---

## If You Don't Have ModMenu / Cloth Config

Edit the config file directly: `.minecraft/config/reality-gauntlet.json`

See [Config File Reference](15-config-file) for the full JSON structure.
