# Installation Guide

**Wiki section: Getting Started**

---

## Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| Minecraft Java Edition | 1.21.1 | Other versions untested |
| Fabric Loader | 0.16.9+ | Not Forge |
| Fabric API | 0.115.6+1.21.1+ | Required |
| Java | 21 | Bundled with modern Minecraft launchers |

---

## Step-by-Step Installation

### 1. Install Fabric Loader

If you haven't already:

1. Go to [fabricmc.net/use](https://fabricmc.net/use/)
2. Download the installer for your OS
3. Run it, select Minecraft 1.21.1, and click **Install**
4. A new Fabric profile will appear in your Minecraft launcher

### 2. Add Fabric API

Fabric API is a required dependency — Reality Gauntlet won't load without it.

1. Download `fabric-api-0.115.6+1.21.1.jar` (or newer) from [Modrinth](https://modrinth.com/mod/fabric-api)
2. Place it in your `mods` folder

### 3. Add Reality Gauntlet

1. Download `reality-gauntlet-1.0.0.jar` from Modrinth
2. Place it in your `mods` folder

### 4. Launch

Select the **Fabric 1.21.1** profile in your launcher and click Play. Reality Gauntlet will detect your hardware and apply settings on first launch.

---

## Mods Folder Location

| OS | Path |
|----|------|
| Windows | `%appdata%\.minecraft\mods` |
| macOS | `~/Library/Application Support/minecraft/mods` |
| Linux | `~/.minecraft/mods` |

Create the `mods` folder if it doesn't exist.

---

## Recommended Companion Mods

Reality Gauntlet is designed to work alongside a performance mod stack. These are all optional but strongly recommended:

| Mod | Why | Link |
|-----|-----|------|
| **Sodium** | Replaces Minecraft's rendering engine — biggest single FPS gain available | [Modrinth](https://modrinth.com/mod/sodium) |
| **Lithium** | Optimizes game logic, physics, and mob AI server-side | [Modrinth](https://modrinth.com/mod/lithium) |
| **Iris** | Shader support — Reality Gauntlet applies a shader-aware performance preset automatically | [Modrinth](https://modrinth.com/mod/iris) |
| **FerriteCore** | Additional BlockState memory deduplication on top of what Reality Gauntlet already does | [Modrinth](https://modrinth.com/mod/ferrite-core) |
| **ModMenu** | Adds a Settings button to the Mods list so you can open the Reality Gauntlet config screen | [Modrinth](https://modrinth.com/mod/modmenu) |
| **Cloth Config** | Required for in-game sliders and toggles to work | [Modrinth](https://modrinth.com/mod/cloth-config) |

### Optimal stack for low-end PCs
```
Fabric Loader 0.16.9+
Fabric API
Sodium
Lithium
Reality Gauntlet
ModMenu
Cloth Config
```

### Optimal stack for mid/high-end PCs with shaders
```
Fabric Loader 0.16.9+
Fabric API
Sodium
Iris
Lithium
FerriteCore
Reality Gauntlet
ModMenu
Cloth Config
```

---

## What Not to Install

| Mod | Why |
|-----|-----|
| **OptiFine** | Conflicts with the mixin targets Reality Gauntlet uses. Use Sodium + Iris instead — they provide better performance and equivalent shader support. |
| **Any Forge mod** | Reality Gauntlet is Fabric-only. |

---

## Verifying the Install

Once in-game, press **F3** to open the debug screen. You should see `reality-gauntlet` listed under the loaded mods. You can also check **ModMenu → Mods** and look for Reality Gauntlet in the list.

If the mod loaded correctly, a line like this will appear in your game log:
```
[Reality Gauntlet] System detected: X cores, XXXMB RAM, GPU: [your GPU], Tier: MID
```

---

## Uninstalling

Simply remove `reality-gauntlet-1.0.0.jar` from your `mods` folder. The config file at `.minecraft/config/reality-gauntlet.json` can also be deleted if you want a clean slate.
