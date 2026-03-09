# Echo Crystal ⚪

**Wiki section: Features / Crystals**

---

The Echo Crystal is a debug and diagnostics tool. It's aimed at players who want to understand what Reality Gauntlet is doing, and at developers contributing to the mod.

---

## What It Does

### Debug Overlay
When **Debug Mode** is on, an extended overlay appears in-game (separate from the Prisma Crystal HUD) showing:

- Entity count in the current dimension
- Frame time (ms per frame)
- JVM heap used / max
- Active Crystal states

### Verbose Logging
When **Verbose Logging** is on, each Crystal logs its activity to the game log (`.minecraft/logs/latest.log`). This includes:

- Auto-Tune FPS samples and decisions
- Chrono Crystal apply/skip decisions
- Shader detection results
- Hardware classification details

Verbose logging generates a lot of log output. Leave it off during normal play.

### Dream Mode (also exposed here)
Dream Mode is also accessible from this tab for convenience — see [Aether Crystal](09-aether-crystal) for details.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Debug Mode | Off | Show extended debug overlay |
| Dream Mode | Off | Suppress all particles and weather |
| Verbose Logging | Off | Write detailed Crystal activity to game log |

---

## For Developers

If you're contributing to Reality Gauntlet, Verbose Logging + Debug Mode together give you full visibility into what the mod is doing at runtime. Combined with the `/mods` command and the F3 screen, you can trace most issues without a debugger.

See [Developer Guide](19-for-developers) for build and contribution instructions.
