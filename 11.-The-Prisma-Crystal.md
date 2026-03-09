# Prisma Crystal 🟠

**Wiki section: Features / Crystals**

---

The Prisma Crystal adds a lightweight FPS HUD overlay to the game screen. It shows your current FPS, active performance mode, and flashes a warning when FPS drops below a threshold.

---

## What It Shows

- **Live FPS** — updated every frame, shown in the configured corner
- **Active mode** — the current preset name (Low-End / Balanced / Ultra / Custom)
- **FPS warning flash** — the counter turns red when FPS drops below the warning threshold

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Show FPS HUD | On | Display the overlay |
| HUD Position | TOP_LEFT | Corner: `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT` |
| FPS Warning Flash | On | Turn the FPS counter red when below threshold |
| Warning Threshold FPS | 30 | FPS value that triggers the red warning |

---

## Notes

- The HUD is separate from Minecraft's built-in F3 debug screen — you don't need to open F3 to see FPS
- The overlay renders on top of the game but below GUI elements (chat, inventory)
- The HUD is hidden automatically when the F3 debug screen is open (to avoid duplication)
