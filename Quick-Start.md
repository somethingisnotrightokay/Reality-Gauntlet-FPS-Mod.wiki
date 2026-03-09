# Quick Start

**Wiki section: Getting Started**

> Already installed? This page gets you from zero to optimized in two minutes.

---

## The Short Version

1. **Install the mod** → [Installation Guide](02-installation)
2. **Launch Minecraft** — Reality Gauntlet detects your hardware and picks a preset automatically
3. **Play** — the mod handles everything else

That's it. You don't have to open the config screen or change anything.

---

## What Happens Automatically on First Launch

When you load into a world for the first time with Reality Gauntlet installed:

1. Your CPU cores, RAM, and GPU are detected
2. Your hardware is classified as **Low**, **Mid**, or **High** tier
3. A matching preset is applied *(Low-End, Balanced, or Ultra)*
4. If Iris shaders are active, render distance and particles are reduced slightly to compensate
5. Settings are saved to `.minecraft/config/reality-gauntlet.json`

From that point, the **Flux Crystal** auto-tuner monitors your FPS every 5 seconds and adjusts settings up or down to hold your target FPS.

---

## Want to Change Something?

Open the config screen: **ModMenu → Reality Gauntlet → Settings**

*(Requires ModMenu and Cloth Config — see [Installation Guide](02-installation))*

From there you can:
- Switch presets instantly with the **Low / Balanced / Ultra** buttons at the top
- Adjust individual settings across nine tabs
- Enable or disable any Crystal's features

Changes save automatically when you close the screen.

---

## Recommended First Steps by Hardware

### Low-end laptop (e.g. i5-7200U, 940MX, 8 GB RAM)
- Open config → click **Low** preset
- Set **Target FPS** to 45 or 60
- Enable **Dream Mode** if you're still struggling (kills all particles and weather)
- Enable **Dynamic FPS** so the game doesn't waste resources when you alt-tab

### Mid-range PC (i5/i7 12th gen, RTX 3060, 16 GB RAM)
- The **Balanced** preset is likely already applied — leave it
- Set **Target FPS** to match your monitor's refresh rate
- Turn **Auto-Tune** on and let it work

### High-end PC (i7/i9 or Ryzen 7, RTX 4070+, 32 GB RAM)
- Apply the **Ultra** preset
- You can raise render distance freely — your hardware can handle it
- Reality Gauntlet's value here is **session stability** over hours, not raw FPS

---

## Key Things to Know

**The mod applies render distance once on world join, not every tick.**  
This is intentional — calling it repeatedly in 1.21.1 causes chunk reload storms. If you change render distance in the config screen, it applies immediately. Otherwise it's set once when you enter the world.

**Auto-Tune only runs when Auto-Tune is enabled and you're not in Custom mode.**  
If you've selected Custom mode, the auto-tuner stops adjusting settings and leaves everything to you.

**Dream Mode is a nuclear option.**  
It kills all particles, rain, and snow rendering. Use it on very low-end hardware only — most players won't want it on all the time.
