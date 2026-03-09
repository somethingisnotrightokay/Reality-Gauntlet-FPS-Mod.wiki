# Full Settings Reference

**Wiki section: Configuration**

---

Every setting Reality Gauntlet exposes, with its default value, valid range, and a description of what it does and when to change it.

---

## Rendering (Chrono Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Render Distance | `renderDistance` | 10 | 2–32 | Chunk radius to fully render. The single biggest FPS lever. |
| Simulation Distance | `simulationDistance` | 8 | 2–32 | Chunk radius to run game logic (mobs, crops, redstone). Can be lower than render distance. |
| Enhanced Chunk Loading | `enhancedChunkLoading` | true | on/off | Pre-queues neighboring chunks when a chunk loads, reducing pop-in. |
| Async Lighting | `asyncLighting` | true | on/off | Runs lighting recalculations on a background thread instead of the main thread. |
| Leaf Face Culling | `leafCulling` | true | on/off | Skips rendering leaf block faces that are hidden by adjacent same-type leaves. |
| Block Entity Culling | `blockEntityCulling` | true | on/off | Skips rendering chests, signs, beacons, etc. beyond cull distance. |
| BE Cull Distance | `blockEntityCullDist` | 64 | 16–256 | Block entity render skip threshold in blocks. |
| Entity Camera Culling | `entityCulling` | true | on/off | Skips rendering entities more than ~90° behind the camera. |

---

## Entity AI (Void Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Skip Distant AI | `skipDistantAI` | true | on/off | Mobs beyond AI distance skip pathfinding ticks. |
| AI Distance | `entityTickDistance` | 32 | 8–128 blocks | Radius within which mobs receive full AI. |
| Entity Cap | `entityCap` | 200 | 0–1000 | Hard cap on entities per dimension. 0 = disabled. |

---

## Memory (Core Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| BlockState Deduplication | `blockStateDeduplication` | true | on/off | Deduplicates BlockState neighbor tables. Saves 200–400 MB RAM. |
| Lazy Block Entities | `lazyTileEntities` | true | on/off | Defers block entity init until first access. |
| GC Interval | `memoryCleanupInterval` | 60 | 0–300 seconds | Seconds between GC hints. 0 = disabled. |
| Memory Leak Fixes | `enableMemoryLeakFixes` | true | on/off | Clears entity caches on world disconnect. |
| GPU Leak Fix | `gpuLeakFixEnabled` | true | on/off | Registers Cleaner on Framebuffer objects to prevent VRAM leaks. |
| Avoid Redundant FB Switch | `avoidRedundantFbSwitch` | true | on/off | Skips redundant framebuffer bind/unbind calls during GUI rendering. |

---

## Auto-Tune (Flux Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Auto-Tune Enabled | `autoTuneEnabled` | true | on/off | Enable live FPS-based auto-tuning. |
| Performance Mode | `performanceMode` | "balanced" | low_end / balanced / ultra / custom | Active preset. Custom disables auto-tune adjustments. |
| Target FPS | `targetFPS` | 60 | 15–240 | The FPS the auto-tuner aims to maintain. |
| Auto-Tune Aggressiveness | `autoTuneAggressiveness` | 5 | 1–10 | How quickly the tuner reacts. Higher = faster reaction, more setting changes. |

---

## Particles & Redstone (Aether Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Particle Throttle | `particleThrottle` | true | on/off | Enable particle density reduction. |
| Particle Density % | `particleDensity` | 80 | 0–100 | Fraction of particles that render. 100 = vanilla. |
| Skip Distant Redstone | `skipDistantRedstone` | true | on/off | Skip redstone update ticks beyond cutoff distance. |
| Redstone Cutoff Distance | `redstoneCutoffDist` | 48 | 16–128 blocks | Redstone beyond this distance skips updates. |
| Dream Mode | `dreamMode` | false | on/off | Suppress all particles, rain, and snow. |
| Scheduled Task Batching | `scheduledTaskBatching` | true | on/off | Batch same-tick world tasks together. |

---

## Dynamic FPS

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Dynamic FPS Enabled | `dynamicFpsEnabled` | true | on/off | Cap FPS when window is not focused. |
| Unfocused FPS Cap | `unfocusedFpsCap` | 15 | 1–60 | FPS limit when game window loses focus. |
| Pause When Minimized | `pauseWhenMinimized` | false | on/off | Drop to ~1 FPS when the window is minimized. |
| Reduce Volume When Unfocused | `reduceVolumeWhenUnfocused` | true | on/off | Lower master volume when window loses focus. |
| Unfocused Volume % | `unfocusedVolumePct` | 30 | 0–100 | Volume level when unfocused. 0 = muted. |

---

## Stutter Fixes

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Remove Thread.yield() | `stutterFixEnabled` | true | on/off | Removes `Thread.yield()` from the render loop, eliminating 1–15ms micro-stutter spikes. |
| Render Thread Priority Boost | `renderThreadBoost` | true | on/off | Sets render thread to MAX_PRIORITY. |
| Limit Chunk Gen Threads | `limitChunkGenThreads` | true | on/off | Prevents chunk generation from using all available CPU cores. |
| Max Chunk Gen Threads | `maxChunkGenThreads` | 0 | 0–16 | Thread limit. 0 = auto (cores − 2, minimum 1). |
| Smooth Boot | `smoothBootEnabled` | true | on/off | Lowers ForkJoin worker thread priority during startup to reduce launch-time stutters. |
| Fast Math | `fastMathEnabled` | true | on/off | Replaces `Math.sin()`/`Math.cos()` with a 65536-entry lookup table. |

---

## HUD (Prisma Crystal)

| Setting | Key | Default | Options | Description |
|---------|-----|---------|---------|-------------|
| Show FPS HUD | `showHUD` | true | on/off | Display the FPS overlay. |
| HUD Position | `hudPosition` | "TOP_LEFT" | TOP_LEFT / TOP_RIGHT / BOTTOM_LEFT / BOTTOM_RIGHT | Corner of the screen for the overlay. |
| FPS Warning Flash | `fpsWarning` | true | on/off | Turn FPS counter red when below threshold. |
| Warning Threshold FPS | `fpsWarningThreshold` | 30 | 10–120 | FPS level that triggers the red warning. |

---

## Debug (Echo Crystal)

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| Debug Mode | `debugMode` | false | on/off | Show extended debug overlay (entity count, frame time, heap). |
| Verbose Logging | `verboseLogging` | false | on/off | Write Crystal activity to game log. |

---

## Compatibility

| Setting | Key | Default | Range | Description |
|---------|-----|---------|-------|-------------|
| DH Compatibility | `dhCompatEnabled` | true | on/off | Reduce vanilla render distance when Distant Horizons is active. |
| DH Vanilla Render Distance | `dhVanillaRenderDist` | 6 | 2–12 | Vanilla chunk radius when DH is installed. |
| Shader Auto Preset | `shaderAutoPreset` | true | on/off | Apply performance adjustments when an Iris shader pack is detected. |
