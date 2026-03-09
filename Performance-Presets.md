# Performance Presets

**Wiki section: Getting Started**

---

Reality Gauntlet has four presets. Three are hardware-matched (Low-End, Balanced, Ultra) and one is a fully manual mode (Custom). You can switch between them at any time from the in-game config screen — no restart needed.

---

## The Presets

### 🔴 Low-End
*For older or underpowered hardware — laptops with mobile CPUs, integrated graphics, or less than 12 GB RAM.*

| Setting | Value |
|---------|-------|
| Render Distance | 6 chunks |
| Simulation Distance | 6 chunks |
| Particle Density | 30% |
| AI Cutoff Distance | 16 blocks |
| Entity Cap | 200 |
| Dynamic FPS | On (15 FPS unfocused) |
| Chunk Gen Thread Limit | On |

**Best for:** i5-7200U · 940MX · 8 GB RAM class hardware. Laptops from 2015–2018. Anything that struggles below 45 FPS in vanilla.

---

### 🟡 Balanced
*The default for most players. Applied automatically when mid-tier hardware is detected.*

| Setting | Value |
|---------|-------|
| Render Distance | 10 chunks |
| Simulation Distance | 8 chunks |
| Particle Density | 70% |
| AI Cutoff Distance | 32 blocks |
| Entity Cap | 500 |
| Dynamic FPS | On (15 FPS unfocused) |
| Chunk Gen Thread Limit | On |

**Best for:** Modern mid-range PCs, gaming laptops, anything running Sodium comfortably above 60 FPS.

---

### 🟢 Ultra
*Maximum fidelity. Reality Gauntlet's value here is session stability over hours, not raw FPS gains.*

| Setting | Value |
|---------|-------|
| Render Distance | 16 chunks |
| Simulation Distance | 12 chunks |
| Particle Density | 100% |
| AI Cutoff Distance | 64 blocks |
| Entity Cap | 1000 |
| Dynamic FPS | On (30 FPS unfocused) |
| Chunk Gen Thread Limit | Off |

**Best for:** i7/i9 or Ryzen 7/9 · RTX 4070+ · 32 GB RAM. Anything that runs Sodium above 200 FPS in vanilla.

---

### ⚙️ Custom
*Full manual control. Auto-Tune is disabled when this mode is active.*

All settings become yours to control. The auto-tuner will not change anything. Use this if you want to hand-tune every value or if you're building a specific farm setup and need predictable tick distances.

---

## Auto-Detection

On first launch, Reality Gauntlet classifies your hardware into three tiers:

| Tier | CPU Cores | RAM | GPU | Applied Preset |
|------|-----------|-----|-----|----------------|
| **LOW** | 1–3 cores, or low clock | < 8 GB | Integrated / mobile | Low-End |
| **MID** | 4–7 cores | 8–24 GB | Dedicated mid-range | Balanced |
| **HIGH** | 8+ cores | 24+ GB | High-end discrete | Ultra |

If you disagree with the detected tier, you can override it by manually selecting a preset in the config screen — this switches the mode to **Custom** and disables auto-detection going forward.

---

## Shader Adjustment

When Iris is installed and shaders are active, Reality Gauntlet automatically reduces these values from your preset's baseline:

| Setting | Reduction |
|---------|-----------|
| Render Distance | −2 chunks |
| Particle Density | −30% |
| AI Cutoff Distance | −8 blocks |

This keeps FPS stable when shaders are enabled. The reduction is applied on top of whatever preset is active, and it reverts if you disable shaders.

---

## Switching Presets

You can switch presets at any time:

1. Open **ModMenu → Reality Gauntlet → Settings**
2. Click **Low**, **Balanced**, or **Ultra** at the top of the screen
3. Settings apply immediately — no restart

Or use the **Cycle Mode** button to cycle through them one at a time. You'll see a confirmation message in your chat bar showing the new active mode.
