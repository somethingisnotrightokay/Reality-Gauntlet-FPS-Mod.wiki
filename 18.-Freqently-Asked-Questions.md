# FAQ & Troubleshooting

**Wiki section: Reference**

---

## Frequently Asked Questions

### General

**Do I need to configure anything after installing?**  
No. Reality Gauntlet detects your hardware and applies a preset automatically. You can open the config screen to adjust things, but the defaults work for most players.

**Does this work with any Minecraft server?**  
Yes. Client-side optimizations (rendering, culling, particles, HUD) work on any server — vanilla, Paper, Forge servers, etc. Server-side optimizations (entity AI throttling, chunk threading) additionally activate if the mod is installed server-side.

**Can I use this without Sodium?**  
Yes. Reality Gauntlet doesn't depend on Sodium. But you should install Sodium anyway — it's the single biggest FPS improvement available for Fabric Minecraft and Reality Gauntlet is designed to work alongside it.

**Does this work with shaders?**  
Yes, via Iris. When Iris is installed and a shader pack is active, Reality Gauntlet automatically applies a performance budget (reduced render distance, fewer particles) to compensate for the shader's GPU load.

**Is OptiFine compatible?**  
No. OptiFine conflicts with the mixin targets this mod uses. Use Sodium + Iris instead — they deliver equivalent or better results.

---

### Performance

**My FPS improved but I'm still getting stutters. Why?**  
Stutters and low average FPS are different problems. If average FPS is fine but you get frame time spikes:
1. Check that **Remove Thread.yield()** is on (Stutter tab) — this fixes the most common stutter source
2. Lower **GC Interval** to 30 seconds (Memory tab) — reduces GC pause frequency
3. Check if you have too many other mods competing for CPU time

**The auto-tuner keeps lowering my render distance. How do I stop it?**  
Either raise **Target FPS** (Performance tab) to a value your hardware can actually sustain, or switch to **Custom** mode which disables auto-tuning entirely.

**Changing the render distance slider in the config screen reloaded all my chunks. Is that a bug?**  
No, that's expected. In Minecraft 1.21.1, any change to render distance causes a chunk reload — this is vanilla behavior. Reality Gauntlet only triggers it when you actually change the value (not every tick like early versions did), but you will still see one reload per slider change. This is unavoidable.

**I switched from Low to Ultra and my FPS got worse. Why?**  
Ultra increases render distance from 6 to 16 chunks, which is a dramatic increase in GPU and CPU load. If your hardware can't sustain it, the auto-tuner will step it back down toward a sustainable level. If you want to keep Ultra without auto-tune reducing it, set **Target FPS** to a lower value.

---

### Features

**Will this break my redstone farm?**  
Only if your farm relies on redstone blocks that are **beyond** your Redstone Cutoff Distance (default 48 blocks). Increase the cutoff distance or disable Skip Distant Redstone if you need consistent redstone behavior at range.

**Will this break my mob farm?**  
Only if your farm relies on mob pathfinding behavior at a distance greater than your AI Distance setting (default 32 blocks). Most kill-chamber designs (fall damage, suffocation, lava) work fine because those are world physics, not entity AI.

**What is Dream Mode and should I use it?**  
Dream Mode suppresses all particles, rain, and snow rendering. It's a significant visual downgrade. Use it only if you're genuinely struggling to reach a playable FPS on low-end hardware and other settings haven't helped enough.

**The FPS counter in the HUD doesn't match the F3 screen. Which is right?**  
Both are reading from the same source (`MinecraftClient.getCurrentFps()`). Minor differences are possible due to when in the frame each reads the value. F3 is the authoritative reference.

---

## Troubleshooting

### The mod isn't loading

1. Check you're using **Fabric Loader**, not Forge
2. Check **Fabric API** is installed and is version `0.115.6+1.21.1` or newer
3. Check the jar filename matches — it should be `reality-gauntlet-1.0.0.jar`
4. Check `.minecraft/logs/latest.log` for error messages

### The config screen doesn't appear in ModMenu

1. Check **ModMenu 11+** is installed
2. Check **Cloth Config 15+** is installed
3. Both are required for the GUI. Without them the mod still works — edit the config JSON directly

### Everything is set to default even though I changed settings

The config saves to `.minecraft/config/reality-gauntlet.json`. Check that file exists and is writable. If you're using a launcher that sandboxes the game directory, the config may be writing to an unexpected location.

### The game crashes on launch

1. Open `.minecraft/logs/latest.log` and look for `[Reality Gauntlet]` in the error
2. Check the [Mixin Reference](20-mixin-reference) — if a mixin failed to apply, the error will name which one
3. All mixins use `require=0` which means they fail gracefully rather than crashing. If you see a crash, it's likely a dependency issue (missing Fabric API) rather than a mixin conflict

### FPS is worse after installing

This can happen if:
- Auto-tune raised render distance higher than what your hardware can sustain (set Target FPS lower)
- Another mod is conflicting (check the compatibility list)
- The BlockState deduplication is running on first launch (it only runs once — subsequent launches won't have this cost)

If the issue persists, try disabling reality gauntlet features one tab at a time via the config screen to isolate the cause.
