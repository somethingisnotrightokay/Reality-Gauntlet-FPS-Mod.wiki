# Core Crystal 🔵

**Wiki section: Features / Crystals**

---

The Core Crystal handles memory management. It targets several known sources of heap bloat and GPU memory leaks in Minecraft 1.21.1.

---

## What It Does

### BlockState Deduplication
Minecraft internally stores a large neighbor-lookup table per BlockState. Many of these tables are structurally identical but exist as separate heap objects. The Core Crystal deduplicates them — pointing identical tables to a single shared instance.

**Expected savings: 200–400 MB RAM** depending on the number of mods installed. More mods = more BlockStates = more savings.

This technique is also used by FerriteCore. If you have both installed, they complement each other (FerriteCore deduplicates additional structures the Core Crystal doesn't touch).

### Periodic GC Hints
Every N seconds (configurable, default 60), the Core Crystal calls `System.gc()` as a hint to the JVM garbage collector. This is a hint, not a command — the JVM may ignore it. But in practice it helps prevent long GC pauses during gameplay by encouraging more frequent, smaller collections.

Set the interval to 0 to disable.

### Lazy Block Entity Init
Block entities (chests, furnaces, beacons, etc.) are deferred from full initialization until they're first accessed. On world join, this reduces the startup spike from loading a chunk-heavy area.

### GPU Framebuffer Leak Fix
Minecraft's `Framebuffer` objects register cleanup through normal GC. When framebuffers are orphaned (during screen transitions, shader changes, etc.) VRAM may not be released promptly, leading to gradual VRAM exhaustion over long sessions.

The Core Crystal registers a `Cleaner` on each Framebuffer that explicitly releases VRAM when the Java object is collected.

### Redundant Framebuffer Bind Prevention
During GUI rendering, Minecraft sometimes binds and unbinds the same framebuffer multiple times per frame. The Core Crystal tracks the last-bound framebuffer and skips redundant bind/unbind calls.

### Memory Leak Fixes on World Disconnect
When you disconnect from a world, certain entity-related caches aren't cleared in vanilla. Over multiple world joins/leaves in a session, this accumulates. The Core Crystal clears these caches on disconnect.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| BlockState Deduplication | On | Deduplicate BlockState neighbor tables. Saves 200–400 MB. |
| Lazy Block Entities | On | Defer block entity init until first access. |
| GC Interval (seconds) | 60 | Seconds between GC hint. 0 = disabled. |
| Memory Leak Fixes | On | Clear entity caches on world disconnect. |
| GPU Leak Fix | On | Register Cleaner on Framebuffer objects. |
| Avoid Redundant FB Switch | On | Skip redundant framebuffer bind/unbind during GUI. |

---

## Tips

- BlockState Deduplication is safe to leave on permanently — it runs once at startup
- Lower the GC Interval to 30 if you're seeing regular FPS stutters every minute or so (classic GC pause symptom)
- The GPU Leak Fix is most valuable in long sessions (2+ hours) or when using Iris shader packs that create many framebuffers
