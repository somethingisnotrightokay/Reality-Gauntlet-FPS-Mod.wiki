# Developer Guide

**Wiki section: Developers**

---

## Requirements

| Tool | Version |
|------|---------|
| Java JDK | 21 |
| Gradle | 8.8 (wrapper included — do not upgrade to 9.x) |
| IDE | IntelliJ IDEA or VS Code with Extension Pack for Java |

---

## Cloning and Building

```bash
git clone https://github.com/realitymod/reality-gauntlet
cd reality-gauntlet

# Windows
gradlew.bat build

# macOS / Linux
./gradlew build
```

Output: `build/libs/reality-gauntlet-1.0.0.jar`

---

## Running in Development

### VS Code
Open the Gradle panel → `Tasks → fabric → runClient`

### IntelliJ
Run the `runClient` Gradle task from the Gradle tool window, or add it as a run configuration.

The game will launch with the mod loaded from source. Changes to Java files require a rebuild before they appear.

---

## Project Structure

```
src/main/java/com/realitymod/
├── RealityGauntlet.java               # Common/server entrypoint (ModInitializer)
├── RealityGauntletClient.java         # Client entrypoint (ClientModInitializer)
├── config/
│   ├── GauntletConfig.java            # All config fields as a plain Java object
│   └── ConfigManager.java             # JSON read/write, preset application, save()
├── modules/
│   ├── ChronoCrystal.java             # Render + sim distance management
│   ├── VoidCrystal.java               # Entity AI throttling
│   ├── CoreCrystal.java               # Memory cleanup and deduplication
│   ├── AetherCrystal.java             # Particle + redstone throttling
│   ├── FluxCrystal.java               # Mode cycling, auto-tune coordination
│   ├── PrismaCrystal.java             # FPS HUD overlay rendering
│   └── EchoCrystal.java               # Debug overlay and logging
├── mixin/                             # 19 mixins, see mixin reference
├── autotune/
│   ├── SystemDetector.java            # CPU/RAM/GPU detection via OSHI + JMX
│   └── AutoTuner.java                 # Rolling FPS average + step-based tuning
├── shader/
│   ├── ShaderDetector.java            # Iris class-presence and state detection
│   └── ShaderPresetManager.java       # Shader-aware preset adjustment
└── gui/
    ├── GauntletConfigScreen.java      # Nine-tab config screen
    └── GauntletModMenuIntegration.java # ModMenu factory registration

src/main/resources/
├── fabric.mod.json                    # Mod metadata and entrypoints
├── reality-gauntlet.mixins.json       # Mixin config (all require=0)
└── assets/reality-gauntlet/lang/
    └── en_us.json                     # Translation strings
```

---

## Key Design Decisions

### `require=0` on All Mixins
Every mixin uses `@Inject(require=0)`. This means if a mixin target method is not found (e.g. Mojang renamed it in a snapshot), the mixin silently does nothing rather than crashing. Reality Gauntlet stays playable even when partially broken by a game update.

### ChronoCrystal Never Resets Its Cache
`ChronoCrystal` tracks the last-applied render and simulation distance. `reloadConfig()` does **not** reset this cache. The cache is only reset on `init()` (first use). This is intentional — resetting the cache would make `apply()` call `getViewDistance().setValue()` on the next tick, causing a chunk reload.

Only actual changes to the values (dragging the slider) should trigger `setValue()`. If you add features that modify render distance, use `apply()` (which checks for change) rather than calling `setValue()` directly.

### GUI Uses No Scissor for Text
`GauntletConfigScreen` adds all text labels as `TextWidget` objects directly via `addDrawableChild()`. No `EnableScissor()` is used around text drawing. This is because Minecraft's font batch renderer anti-aliases glyph edges at scissor clip boundaries, which makes text look blurry at low GUI scales.

Background fills and section highlights use `ctx.fill()` which clips cleanly. Text uses widget-level Y bounds checking instead of scissor.

### SystemDetector Fully-Qualifies OSHI Imports
All OSHI class references in `SystemDetector` use fully-qualified names inside `try/catch` blocks with no top-level imports. This prevents `NoClassDefFoundError` on environments where OSHI isn't available (dedicated servers, alternative launchers). If OSHI detection fails, the detector falls back to JMX-based CPU/RAM detection with "Unknown GPU".

---

## Adding a New Setting

1. Add a field to `GauntletConfig.java` with a sensible default
2. Add a getter/toggle/slider in the relevant tab method in `GauntletConfigScreen.java`
3. Add a row to the appropriate section in `14-config-reference.md`
4. If the setting needs runtime application (not just saved to JSON), wire it into the relevant Crystal's `reloadConfig()` method

---

## Adding a New Mixin

1. Create the class in `src/main/java/com/realitymod/mixin/`
2. Add `@Inject(require=0)` to every injection point
3. Register it in `src/main/resources/reality-gauntlet.mixins.json`
4. Add it to the table in [Mixin Reference](20-mixin-reference)

Always test with Sodium, Iris, and ModMenu installed — these mods modify many of the same classes and injection conflicts are possible.

---

## Gradle Version Warning

Do **not** upgrade the Gradle wrapper beyond 8.8. Fabric Loom 1.7.4 is incompatible with Gradle 9.x and the build will fail silently or throw dependency resolution errors. The wrapper is pinned in `gradle/wrapper/gradle-wrapper.properties`.
