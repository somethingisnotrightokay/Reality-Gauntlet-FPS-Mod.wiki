# Mod Compatibility

**Wiki section: Reference**

---

## Fully Compatible Mods

These mods work alongside Reality Gauntlet with no known issues. Installing them together is recommended.

| Mod | Version Tested | Notes |
|-----|---------------|-------|
| **Sodium** | 0.6.x for 1.21.1 | Highly recommended. Replaces MC's rendering engine. Reality Gauntlet's culling and render distance features complement Sodium's chunk rendering. |
| **Iris Shaders** | 1.7.x for 1.21.1 | Reality Gauntlet detects Iris and applies a shader budget (−2 render dist, −30% particles, −8 AI dist) when a shader pack is active. |
| **Lithium** | 0.13.x for 1.21.1 | Recommended. Server-side game logic optimization. No overlap with Reality Gauntlet's mixin targets. |
| **FerriteCore** | 7.x for 1.21.1 | Recommended. Deduplicates additional memory structures that Reality Gauntlet doesn't touch. The two complement each other. |
| **ModMenu** | 11.x for 1.21.1 | Required for the in-game Settings button. |
| **Cloth Config** | 15.x for 1.21.1 | Required for in-game sliders and toggles. |
| **Distant Horizons** | 2.x | Reality Gauntlet detects DH and reduces vanilla render distance to `dhVanillaRenderDist` (default 6 chunks) when DH is present, letting DH handle the extended view. |
| **EntityCulling** | Latest | No conflict. Reality Gauntlet includes its own camera-based entity culling — both can run simultaneously. |
| **Debugify** | Latest | No conflict. |
| **ImmediatelyFast** | Latest | No conflict. Complementary — handles GUI batching, Reality Gauntlet handles game-side perf. |

---

## Incompatible Mods

| Mod | Reason |
|-----|--------|
| **OptiFine** | OptiFine replaces large portions of the rendering pipeline and conflicts with the mixin targets that Reality Gauntlet, Sodium, and Iris all use. Do not install OptiFine alongside any Fabric performance mod. Use Sodium + Iris instead — they provide equivalent or better results. |
| **Forge mods** | Reality Gauntlet is Fabric-only. Forge and Fabric are separate mod loaders and cannot be mixed. |
| **NeoForge mods** | Same as above. |

---

## Potentially Conflicting Mods

These mods may work but have overlapping features. They don't cause crashes but you may get redundant behavior:

| Mod | Notes |
|-----|-------|
| **Dynamic FPS** (standalone) | Reality Gauntlet includes its own Dynamic FPS implementation. Running both is harmless but redundant. |
| **Smooth Boot** (standalone) | Same — Reality Gauntlet includes Smooth Boot behavior via `SmoothBootMixin`. |
| **StutterFix** (standalone) | Reality Gauntlet includes Thread.yield() removal via `ThreadPriorityMixin`. |
| **SuperFastMath** | Reality Gauntlet includes Fast Math via `FastMathMixin`. Running both may cause the lookup table to be registered twice, which is harmless. |

---

## Distant Horizons — Detailed Compat Notes

When Distant Horizons is installed, Reality Gauntlet:

1. Detects DH via class lookup at startup
2. If `dhCompatEnabled` is true, clamps vanilla render distance to `dhVanillaRenderDist` (default 6)
3. The auto-tuner respects this clamp and won't raise vanilla render distance above `dhVanillaRenderDist`

This means DH handles the extended view distance (32–128 chunks) while Reality Gauntlet keeps the vanilla render distance low to avoid double-rendering overhead.

If you want to use Reality Gauntlet without DH compat mode (i.e. run both at full render distance), set `dhCompatEnabled` to false in the config.

---

## Iris Shaders — Detailed Compat Notes

Reality Gauntlet uses `ShaderDetector` to:

1. Check if Iris classes are present on the classpath
2. Query whether shaders are currently enabled
3. Read the active shader pack name

When shaders are active at world join, the auto-tuner applies a budget reduction on top of the current preset. When shaders are disabled, this budget is not applied. The adjustment is re-evaluated each world join.

The `shaderAutoPreset` setting controls whether this adjustment fires. Set it to false if you want Reality Gauntlet to ignore shader state entirely.
