# Performance Benchmarks

**Wiki section: Reference**

> ⚠️ **These are rough estimates, not measured benchmarks.** Numbers are based on known hardware characteristics, community reports for these specific hardware combinations, and Sodium's documented rendering improvements. Your results will vary depending on your world, loaded chunks, entity count, Java flags, and background processes. Treat these as a general guide, not a guarantee.

---

## Test Conditions (Hypothetical)

If you want to reproduce similar results yourself:

- Minecraft 1.21.1, no resource packs
- Superflat world with 500 passive mobs in a 32×32 block pen (stress scenario)
- Standing still, facing a loaded chunk wall
- 2-minute sample, dropping first 30 seconds for warmup
- JVM flags: `-Xmx4G -Xms2G -XX:+UseG1GC`

---

## Low-End — Intel i5-7200U · Nvidia 940MX · 8 GB RAM

*2017-era mid-range laptop. 15W dual-core mobile CPU, 2 GB VRAM, DDR4-2133.*  
*The CPU is the bottleneck — Sodium helps but can't fully overcome a dual-core 15W chip in a CPU-heavy Java game.*

| Setup | Render Distance | Est. Avg FPS | Est. 1% Low | Feel |
|-------|----------------|-------------|------------|------|
| Vanilla only | 8 chunks | ~25–40 | ~12–18 | Choppy, regular stutters |
| + Sodium | 8 chunks | ~45–65 | ~28–38 | Playable but inconsistent |
| + Sodium + **Reality Gauntlet** | Auto (6 chunks) | ~55–80 | ~38–52 | Noticeably smoother, fewer drops |

**What Reality Gauntlet specifically adds on this hardware:**
- Drops to 6 chunk render distance (Low preset) — frees both GPU and CPU
- Removes `Thread.yield()` from render loop — eliminates 1–15ms stutter spikes
- Boosts render thread to MAX_PRIORITY — helps on a 2-core CPU where thread scheduling matters
- Cuts entity AI beyond 16 blocks — mob farms become significantly more viable
- Throttles particles to 30% — particles are expensive on a 940MX

> The gains are more noticeable in **1% lows** than in average FPS. On this hardware class, the improvement is felt as smoother, more consistent play rather than a large FPS number increase.

---

## Mid-Range — Intel Core i5-12600K (or similar) · RTX 3060 · 16 GB RAM

*Modern mid-range gaming PC. This is where the Sodium + Fabric stack shines most — the GPU can handle Sodium's optimized rendering at high FPS, and the CPU is no longer the wall.*

| Setup | Render Distance | Est. Avg FPS | Est. 1% Low | Feel |
|-------|----------------|-------------|------------|------|
| Vanilla only | 12 chunks | ~80–120 | ~45–65 | Good but inconsistent |
| + Sodium | 12 chunks | ~200–300 | ~130–180 | Very smooth |
| + Sodium + **Reality Gauntlet** | Auto (10 chunks) | ~220–320 | ~160–210 | Smooth + stable floor |

**What Reality Gauntlet specifically adds on this hardware:**
- At this tier Sodium does the heavy rendering work; Reality Gauntlet's contribution is **consistency**
- Entity AI throttling prevents FPS dips in mob-heavy areas (farms, villages with many NPCs)
- Memory deduplication saves 200–400 MB — over a 3-hour session this prevents GC pauses from heap pressure
- Auto-Tune adjusts render distance if you enter a shader-heavy or entity-heavy area without manual intervention

---

## High-End — AMD Ryzen 7 7700X (or similar) · RTX 4070 · 32 GB RAM

*High-end gaming desktop. Vanilla Minecraft is already smooth at this tier. Reality Gauntlet's value here is long-session stability and protection in worst-case scenarios.*

| Setup | Render Distance | Est. Avg FPS | Est. 1% Low | Feel |
|-------|----------------|-------------|------------|------|
| Vanilla only | 16 chunks | ~200–350 | ~120–200 | Very smooth |
| + Sodium | 16 chunks | ~400–600+ | ~280–400 | Extremely smooth |
| + Sodium + **Reality Gauntlet** | Auto (16 chunks) | ~420–640+ | ~300–430 | Same, better over time |

**What Reality Gauntlet specifically adds on this hardware:**
- Raw average FPS gain is minimal — hardware isn't the bottleneck
- The VRAM leak fix matters most here — long sessions (4–6 hours) with Iris shader packs can accumulate framebuffer VRAM leaks; the fix prevents the gradual slowdown
- Auto-Tune acts as a safety net when you switch to shaders or enter an extreme-entity area, preventing the player from having to manually adjust settings
- BlockState deduplication still saves RAM, which reduces GC frequency over long sessions

---

## With Iris Shaders Active (Mid-Range Hardware)

Shader packs dramatically increase GPU load. Reality Gauntlet's shader budget reduces settings automatically.

| Setup | Shader Pack | Render Dist | Est. Avg FPS |
|-------|-------------|-------------|-------------|
| Vanilla + Iris + Complementary | Medium | 12 chunks | ~40–70 |
| + Sodium + Iris + Complementary | Medium | 12 chunks | ~60–100 |
| + Sodium + Iris + Complementary + **Reality Gauntlet** | Medium | Auto (10 chunks) | ~70–110 |

Reality Gauntlet's −2 chunk render distance reduction when shaders are active accounts for most of that gain.

---

## Why Your Results May Differ

- **World type matters a lot.** A superflat world with no mobs renders dramatically faster than a survival world with chunk-generated terrain, villages, and 200 loaded entities
- **Java flags matter.** `-XX:+UseG1GC` with appropriate heap sizing can reduce GC pause time by 30–50%
- **Background processes.** A browser with 20 tabs open reduces available CPU cache and RAM bandwidth
- **Windows vs Linux.** Linux typically achieves 5–15% higher FPS in Minecraft due to lower system overhead and better Java scheduler behavior

For the most accurate results, benchmark your specific setup using the [Atum mod](https://modrinth.com/mod/atum) for consistent spawn conditions, or the F3 screen's ms/tick readout.
