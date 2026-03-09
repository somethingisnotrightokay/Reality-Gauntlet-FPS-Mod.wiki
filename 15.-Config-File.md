# Config File (JSON)

**Wiki section: Configuration**

---

Reality Gauntlet stores all settings in a single JSON file. You can edit this directly if you don't have ModMenu/Cloth Config installed, or if you want to apply settings in bulk.

**Location:** `.minecraft/config/reality-gauntlet.json`

---

## Default Config File

```json
{
  "renderDistance": 10,
  "simulationDistance": 8,
  "asyncLighting": true,
  "enhancedChunkLoading": true,

  "entityTickDistance": 32,
  "entityCap": 200,
  "skipDistantAI": true,

  "lazyTileEntities": true,
  "asyncBlockUpdates": false,
  "memoryCleanupInterval": 60,

  "skipDistantRedstone": true,
  "redstoneCutoffDist": 48,
  "scheduledTaskBatching": true,
  "particleThrottle": true,
  "particleDensity": 80,

  "autoTuneEnabled": true,
  "performanceMode": "balanced",
  "targetFPS": 60,
  "autoTuneAggressiveness": 5,

  "showHUD": true,
  "hudPosition": "TOP_LEFT",
  "fpsWarning": true,
  "fpsWarningThreshold": 30,

  "debugMode": false,
  "dreamMode": false,
  "verboseLogging": false,

  "entityCulling": true,
  "blockEntityCulling": true,
  "blockEntityCullDist": 64,
  "leafCulling": true,

  "dynamicFpsEnabled": true,
  "unfocusedFpsCap": 15,
  "reduceVolumeWhenUnfocused": true,
  "unfocusedVolumePct": 30,
  "pauseWhenMinimized": false,

  "stutterFixEnabled": true,
  "renderThreadBoost": true,
  "limitChunkGenThreads": true,
  "maxChunkGenThreads": 0,
  "smoothBootEnabled": true,

  "fastMathEnabled": true,

  "gpuLeakFixEnabled": true,
  "avoidRedundantFbSwitch": true,

  "enableMemoryLeakFixes": true,
  "blockStateDeduplication": true,

  "dhCompatEnabled": true,
  "dhVanillaRenderDist": 6,

  "shaderAutoPreset": true,
  "lastDetectedShaderPack": ""
}
```

---

## Preset Configs

### Low-End Preset
```json
{
  "renderDistance": 6,
  "simulationDistance": 6,
  "entityTickDistance": 16,
  "entityCap": 200,
  "particleDensity": 30,
  "performanceMode": "low_end",
  "targetFPS": 45
}
```

### Balanced Preset
```json
{
  "renderDistance": 10,
  "simulationDistance": 8,
  "entityTickDistance": 32,
  "entityCap": 500,
  "particleDensity": 70,
  "performanceMode": "balanced",
  "targetFPS": 60
}
```

### Ultra Preset
```json
{
  "renderDistance": 16,
  "simulationDistance": 12,
  "entityTickDistance": 64,
  "entityCap": 1000,
  "particleDensity": 100,
  "performanceMode": "ultra",
  "targetFPS": 144
}
```

---

## Notes

- The file is created automatically on first launch with default values
- The file is saved every time you change a setting in the GUI, and when you close the config screen
- Unknown keys are ignored — it's safe to add comments in a separate file, but standard JSON doesn't support comments in the main config
- If the file is corrupted or missing, Reality Gauntlet regenerates it with defaults on next launch
- `lastDetectedShaderPack` is written automatically by the mod and doesn't need to be edited manually
