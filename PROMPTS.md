# Prompts Used in This Benchmark

All extended 90-second scenes were given the **exact same creative and technical brief** (with strict folder isolation enforced on subsequent runs so no model could read or inspect sibling scenes).

---

## 1. Initial 48-Second Prototype Prompt (`stargate-ship-wars` — GPT-6.3 Astra via Pi)

```text
Create a breathtaking, feature-film-quality Stargate space battle scene in Three.js inside `stargate-ship-wars/index.html` (one self-contained HTML file using an import map with a pinned Three.js version, no build step required).

### Creative Vision & Art Direction
- Setting: High orbit directly above Earth (or a lush Earth-like planet) with a dramatic curving planetary limb, custom procedural Earth shader (continents, oceans, swirling cloud layer, luminous Fresnel blue atmosphere rim, subtle city lights on the night side across the terminator), deep starfield, distant nebula dust, and a blazing directional sun rim light.
- Scale & Density: Make it feel like a genuinely massive, chaotic, cinematic fleet battle — NOT two boxes shooting lines in empty space. Fill the battlespace with capital ships, fighter swarms, flak, plasma volleys, beam weapons, shield ripples, debris fields, and volumetric-style explosions.
- Iconic Stargate Fleet Silhouettes (all procedurally built in code with rich greebling, lighting strips, and engine glows):
  1. Tau'ri BC-304 Daedalus-class Battlecruisers: Twin-hull forward flight pods, bridge tower, glowing blue sublight engines, rapid-fire railgun tracers, and signature bright cyan-blue Asgard Plasma Beams that lance across space and carve into enemy shields.
  2. Goa'uld Ha'tak-class Motherships: Iconic golden pyramid core surrounded by the triangular/hexagonal outer superstructure with warm amber lights, firing heavy orange-gold Staff Cannon plasma bolts.
  3. Fighter Swarms: Agile F-302 interceptors and curved-wing Death Gliders weaving between capital ship hulls in high-speed dogfights with glowing contrails and laser bursts.
  4. Hyperspace Window / Reinforcements: A dramatic swirling blue-violet Stargate hyperspace window opening mid-battle as a reinforcing Daedalus-class ship emerges into the fight.
- Shield & Destruction VFX: Translucent hexagonal/energy shield domes that flash and ripple at exact impact zones (cyan for Tau'ri, gold for Goa'uld), chain-reaction hull explosions with bright flash lights, expanding shockwave rings, and drifting burning debris.

### Cinematic Multi-Shot Choreography & Live Wallpaper Mode
- Direct this like a sci-fi movie sequence with 6+ distinct, seamless cinematic camera shots that cycle continuously so it works effortlessly as a Live Wallpaper.
- Build a 100% procedural Web Audio API sound engine with a minimal auto-fading corner HUD (M sound, Space pause/play, C camera mode, H hide UI, 1-6 shots).
- Use ACESFilmicToneMapping, UnrealBloomPass, smooth 60fps performance, and zero console errors.
```

---

## 2. Main 90-Second 3-Act Benchmark Prompt (Used for Codex, Claude, DeepSeek, GLM-5.4, Muse Ember, Gemini 4 Neon)

```text
Create a breathtaking, feature-film-quality Stargate orbital space battle in Three.js inside `<target-folder>/index.html` (one self-contained HTML file using an import map with a pinned Three.js version, no build step required).

### STRICT ISOLATION RULE
- Do NOT list, inspect, grep, or read any sibling directories or files outside `<target-folder>/`. Build everything 100% from scratch with a clean slate.

### Creative Vision & Art Direction
- Setting: High orbit directly above Earth with a sweeping, majestic planetary limb, custom procedural Earth shader (detailed continents, specular oceans, animated swirling cloud layer, luminous Fresnel blue atmosphere rim, warm city lights glowing on the night side across the terminator), deep layered starfield, subtle cosmic nebula dust, and a blazing directional sun rim light with subtle lens flare.
- Scale & Density: Make this feel like a true big-budget sci-fi movie climax — dense, chaotic, monumental, and alive. Fill the battlespace with multiple capital ships, dense fighter swarms, flak bursts, missile salvos, plasma volleys, beam weapons, glowing shield ripples, shockwaves, and drifting debris fields.
- Iconic Stargate Fleet Silhouettes (all procedurally crafted in code with rich greebling, armor plating, window strips, turrets, and engine plumes):
  1. Tau'ri BC-304 Daedalus-class Battlecruisers: Twin-hull forward flight pods, recessed hangar bays, bridge tower, glowing cyan-blue sublight engines, rapid-fire railgun tracer streams, missile barrages, and signature blinding cyan-blue Asgard Plasma Beams that lance across space and carve into enemy shields.
  2. Goa'uld Ha'tak-class Motherships: Iconic golden pyramid core surrounded by the massive triangular/hexagonal outer superstructure with warm amber running lights, firing heavy orange-gold Staff Cannon plasma bolts and energy salvos.
  3. Fighter Swarms: Agile F-302 interceptors and curved-wing Death Gliders weaving tightly around capital ship hulls in high-speed dogfights with glowing engine contrails and laser bursts.
  4. Hyperspace Window / Reinforcements: A dramatic swirling blue-violet Stargate hyperspace window tearing open mid-battle as a reinforcing Daedalus-class battlecruiser emerges with full shields and opens fire immediately.
- Shield & Destruction VFX: Translucent hexagonal/energy shield domes that flash and ripple at exact impact coordinates (cyan for Tau'ri, gold for Goa'uld), cascading hull explosions with dynamic point-light flashes, expanding plasma shockwave rings, and spinning glowing hull debris.

### Extended 3-Act Cinematic Choreography (90-Second Seamless Loop / Live Wallpaper)
Direct this as an extended ~90-second seamless 3-act cinematic sequence with 9 distinct, dramatic camera shots so it plays like a sci-fi short film and works beautifully as an endless Live Wallpaper:
1. Act I — Orbital Horizon Establish (0–10s): Majestic sweep over Earth's glowing blue limb and terminator as the Goa'uld Ha'tak armada advances into orbit.
2. Hyperspace Reinforcement Arrival (10–20s): Tight dramatic framing as a swirling blue-violet hyperspace window tears open and a BC-304 Daedalus-class battlecruiser bursts into the battlespace.
3. First Contact Broadside (20–30s): Low hero angle skimming along the BC-304 hull as railguns bark and Asgard plasma beams slam into a Ha'tak's flaring golden shields.
4. Trench / Hull Dogfight Flyby (30–40s): High-speed tracking camera weaving with F-302s and Death Gliders between massive superstructures through flak, tracers, and close explosions.
5. Act II — Full Fleet Panorama (40–50s): Grand high-altitude tactical sweep over the clouds showing the entire orbital engagement, criss-crossing beams, missile arcs, and fighter trails.
6. Under Fire — Shield Stress (50–60s): Intense close-up on a Daedalus bow absorbing heavy golden Staff Cannon barrages, cyan shield ripples flaring across the hull with subtle camera shake.
7. Counter-Barrage & Flank Maneuver (60–70s): Sweeping arc as two BC-304s coordinate concentrated Asgard plasma beams and missile salvos onto a lead Ha'tak.
8. Act III — Shield Collapse & Core Detonation (70–80s): Dramatic focus as the crippled Ha'tak's golden shields shatter, followed by cascading hull blasts, a blinding core detonation, and an expanding shockwave ring.
9. Hero Pull-Back into Seamless Loop (80–90s): Grand cinematic retreat over the burning debris field and Earth's sunlit atmosphere, transitioning cleanly back to Shot 1.

### Procedural Web Audio Soundscape
- Build a rich, 100% procedural Web Audio API sound engine (no external audio files):
  - Deep cinematic orbital ambience + subtle evolving sci-fi tension drone/pulse.
  - Distinct weapon & event SFX synced to on-screen action: crackling Asgard beam hums, heavy Goa'uld staff cannon thumps, rapid railgun chatter, hyperspace tear whoosh, fighter flybys, shield impact resonance, and deep muffled orbital explosions.
- Respect browser autoplay policies gracefully: include a sleek, minimal corner HUD (auto-fades in Live Wallpaper mode) with Sound Toggle (M), Pause/Play (Space), Camera Mode (C — Auto Director / Free Orbit), Shot Selector (1–9), and Hide UI (H) for a pure live wallpaper view.

### Technical Polish & Verification
- Use ACESFilmicToneMapping, UnrealBloomPass (tuned so beams, engines, shields, and Earth's atmosphere glow cinematically without washing out), and smooth 60fps performance (instanced meshes / pooled particles where helpful).
- Keep video rendering secondary — do NOT run FFmpeg or encode MP4s. Focus 100% on making the live Three.js experience look extraordinary in the browser.
- Verify the finished `index.html` in headless Chromium (if available) or syntax-check thoroughly to ensure zero console or runtime errors.
```

---

## 3. Bugfix Prompt — `stargate-ship-wars-claude-fixed` (Claude Opus 5.5 `xhigh`)

Targeted 4 user-observed visual/camera bugs in the original Claude Opus 5.5 scene:
1. **Deformed linear/dashed projectiles & contrails during camera motion (Acts 1–2):** Fixed 3D vertex widening -> switched to near-plane clipping + screen-space perpendicular widening.
2. **Stray continuous yellow beams at nonsensical angles (~42s & elsewhere):** Root cause turned out to be **shared scratch vector (`_v1`) aliasing** across fighter-aimed bolts, missiles, explosions, and audio (~220k bolt-frames fixed to 0).
3. **Shot 4 (30–40s) fighter teleporting / desync:** Fixed abrupt steering push, noisy finite-difference orientation, hero curve precision, and lock-stepped Shot 4 camera to the exact same `t` (camera jerk `4.587 -> 0.228`).
4. **Shot 9 (80–90s) post-detonation light shafts & disoriented camera:** Faded edge-on detonation rings, ceased post-detonation stray firing, and choreographed a smooth pull-back matching Shot 1's exact pose.

---

## 4. Bugfix Prompt — `stargate-ship-wars-glm-fixed` (GLM 5.3 Flash `max`)

Targeted severe **black rectangular/square tile blocks** appearing on hardware GPUs (classic `UnrealBloomPass` mip-chain `NaN` / `Infinity` propagation):
1. Audited and replaced 8× `pow(negative, 2.0)` GLSL calls with `exp(-x*x)` (undefined in GLSL; hidden by SwiftShader, produces `NaN` on real GPUs).
2. Added `normalize(0)`, `atan(0,0)`, and JS `NaN` guards across beams, fighters, and triplanar materials.
3. Added a **pre-bloom NaN/Inf + HDR sanitizer pass** (clamping HDR luminance to `16.0` to eliminate HalfFloat `65504` overflows from high-intensity point lights).
