# Mixin Reference

**Wiki section: Developers**

---

Reality Gauntlet uses 19 mixins. All use `require=0` — if a target method is not found, the mixin silently no-ops rather than crashing.

---

## Full Mixin Table

| Class | Target Class | Target Method | What It Does |
|-------|-------------|---------------|-------------|
| `BlockEntityCullMixin` | `BlockEntityRenderDispatcher` | `render` | Skips `render()` call for block entities beyond `blockEntityCullDist` blocks |
| `ChunkGenThreadLimitMixin` | `ServerChunkManager` | `tick(BooleanSupplier, boolean)` | Caps the number of active chunk generation threads when `limitChunkGenThreads` is on |
| `ClientTickMixin` | `MinecraftClient` | `tick` | Applies Chrono Crystal render/sim distance once on world join |
| `DynamicFpsMixin` | `MinecraftClient` | `render(boolean)` | Caps FPS when window is unfocused; pauses when minimized |
| `EntityCullMixin` | `WorldRenderer` | `renderEntities` | Skips entity render calls for entities beyond ~90° behind the camera |
| `EntityTickMixin` | `World` | `tickEntities` | Skips pathfinding tick for entities beyond `entityTickDistance` from the nearest player |
| `FastMathMixin` | `MathHelper` | Static initializer | Replaces `sin()`/`cos()` with 65536-entry lookup table |
| `FramebufferLeakMixin` | `SimpleFramebuffer` | `<init>` | Registers a JVM `Cleaner` on each framebuffer to release VRAM when GC collects the object |
| `GameRendererMixin` | `GameRenderer` | `render` | Entry point for render thread priority boost and redundant framebuffer skip |
| `LeafCullMixin` | `BlockModelRenderer` | `renderSmooth`, `renderFlat` | Cancels render calls for leaf faces hidden by adjacent same-type leaf blocks |
| `ParticleClientMixin` | `ParticleManager` | `addParticle` | Randomly drops particle spawn calls based on `particleDensity`; always drops when `dreamMode` is on |
| `ParticleManagerMixin` | `ClientWorld` | `addParticle` | Secondary particle throttle intercept at world level |
| `RainCullMixin` | `WorldRenderer` | `renderWeather` | Skips rain and snow rendering when `dreamMode` is on |
| `RedstoneMixin` | `World` | `updateNeighborsAlways` | Skips redstone block updates beyond `redstoneCutoffDist` from the nearest player |
| `ServerChunkManagerMixin` | `ServerChunkManager` | `tick(BooleanSupplier, boolean)` | Async lighting gate — routes lighting updates off main thread when `asyncLighting` is on |
| `SmoothBootMixin` | `ForkJoinPool` | `<init>` | Lowers ForkJoin worker thread priority during startup to reduce launch stutter |
| `ThreadPriorityMixin` | `Util` | `create` | Removes `Thread.yield()` from render loop; boosts render thread to MAX_PRIORITY |
| `WorldRendererMixin` | `WorldRenderer` | `renderSky`, `render` | Entry point for leaf culling flag check; Dream Mode sky/weather suppression |
| `WorldTickMixin` | `ClientWorld` | `tickEntities` | Scheduled task batching — groups same-tick world tasks |

---

## Mixin Injection Points

All injections use `@At("HEAD")` or `@At("TAIL")` unless noted. No `@Overwrite` is used — all injections are additive and cancel-only, meaning they add behavior or cancel the original call rather than replacing it.

| Mixin | Injection Style | Cancel? |
|-------|---------------|---------|
| `BlockEntityCullMixin` | `@Inject HEAD` | Yes — cancels render if beyond cull dist |
| `ChunkGenThreadLimitMixin` | `@Inject HEAD` | No — modifies thread pool size |
| `ClientTickMixin` | `@Inject TAIL` | No — side effect only |
| `DynamicFpsMixin` | `@Inject HEAD` | Yes — cancels frame or delays |
| `EntityCullMixin` | `@Inject HEAD` | Yes — cancels render if behind camera |
| `EntityTickMixin` | `@Inject HEAD` | Yes — cancels AI tick if beyond range |
| `FastMathMixin` | Static init redirect | No — replaces table |
| `FramebufferLeakMixin` | `@Inject TAIL` | No — registers Cleaner after construction |
| `GameRendererMixin` | `@Inject HEAD` | No — side effect only |
| `LeafCullMixin` | `@Inject HEAD` | Yes — cancels face render |
| `ParticleClientMixin` | `@Inject HEAD` | Yes — randomly cancels spawn |
| `ParticleManagerMixin` | `@Inject HEAD` | Yes — randomly cancels spawn |
| `RainCullMixin` | `@Inject HEAD` | Yes — cancels weather render |
| `RedstoneMixin` | `@Inject HEAD` | Yes — cancels update if beyond cutoff |
| `ServerChunkManagerMixin` | `@Inject HEAD` | No — routes to background thread |
| `SmoothBootMixin` | `@Inject TAIL` | No — lowers thread priority |
| `ThreadPriorityMixin` | `@Inject TAIL` | No — boosts thread priority |
| `WorldRendererMixin` | `@Inject HEAD/TAIL` | Conditional |
| `WorldTickMixin` | `@Inject HEAD` | No — batches tasks |

---

## Known Fragile Targets

These mixin targets have been renamed or had signatures changed between MC versions. If you're porting to a new MC version, check these first:

| Mixin | Risk | Notes |
|-------|------|-------|
| `LeafCullMixin` | Medium | `renderSmooth`/`renderFlat` return void in 1.21.1. Earlier versions returned boolean. Descriptor must match exactly. |
| `ServerChunkManagerMixin` | Medium | `tick(BooleanSupplier, boolean)` — the `boolean tickChunks` second param was added in 1.21.1. Earlier versions have `tick(BooleanSupplier)`. |
| `ChunkGenThreadLimitMixin` | Medium | Same signature as above. |
| `ParticleClientMixin` | Medium | `addParticle(ParticleEffect, double×6)` returns `@Nullable Particle` — do not use `CallbackInfoReturnable<Void>`. |
| `DynamicFpsMixin` | Low | `render(boolean)` overload — may be removed by Mojang. `require=0` protects against this. |

---

## Adding a New Mixin

1. Create the class under `mixin/`
2. Always use `require=0`
3. Register in `reality-gauntlet.mixins.json`:
```json
{
  "mixins": [
    "YourNewMixin"
  ]
}
```
4. Test with Sodium and Iris installed — both modify many of the same render classes
