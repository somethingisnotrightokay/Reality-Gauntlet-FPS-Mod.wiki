# Void Crystal 🟣

**Wiki section: Features / Crystals**

---

The Void Crystal reduces CPU overhead from entity AI. In vanilla Minecraft, every loaded mob runs its full AI every tick regardless of how far away it is from any player. The Void Crystal skips pathfinding for mobs beyond a configurable range.

---

## What It Does

- Mobs beyond **AI Distance** skip their pathfinding tick entirely
- Mobs within range behave completely normally — no changes to vanilla behavior in-range
- An optional **Entity Cap** puts a hard limit on total entities per dimension

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Skip Distant AI | On | Enable the AI distance throttle |
| AI Distance | 32 blocks | Mobs beyond this distance skip pathfinding |
| Entity Cap | 200 | Hard cap on entities per dimension. 0 = disabled |
| Entity Camera Culling | On | Don't render entities more than ~90° behind the camera |
| Block Entity Culling | On | Skip rendering block entities (chests, signs, beacons) beyond cull distance |
| BE Cull Distance | 64 blocks | Block entities beyond this range skip rendering |

---

## Does This Break Mob Farms?

**No**, with an important clarification:

Mobs beyond AI Distance skip **pathfinding** — they don't move, don't search for targets, and don't navigate. However:

- Mobs still **exist** and still **spawn** normally
- Mobs still **take damage** and **die** normally
- Mobs that wander into your AI range resume full AI immediately
- Killing mechanisms (fall traps, lava, suffocation) still work because those are world physics, not entity AI

For most farm designs, the mobs just stand still outside your AI radius and move normally once they're within range. Farms that rely on mobs walking into a collection point at a distance > AI Distance may need the AI Distance raised to include the full farm.

---

## Interaction with Auto-Tune

The auto-tuner reduces AI Distance as its **second** step when FPS is below target (after reducing particles). It steps down by 8 blocks at a time, with a minimum of 8 blocks.

---

## Tips

- The default of 32 blocks matches vanilla behavior in most scenarios — the player's "awareness bubble" is naturally around 32 blocks
- Raising AI distance to 64+ on high-end hardware gives more natural mob behavior at the cost of CPU
- Block Entity Culling is cheap to enable — block entities that aren't being rendered still tick normally, only the render call is skipped
