# Stargate Orbital Space Battle — Three.js Multi-Model AI Benchmark

A side-by-side creative coding & 3D engineering benchmark comparing frontier AI models on a single complex prompt: **building a 90-second, 3-act, 9-shot Stargate orbital space battle in a single self-contained Three.js HTML file** — complete with procedural Earth shaders, BC-304 Daedalus & Goa'uld Ha'tak capital ships, F-302 / Death Glider dogfights, Asgard plasma beams, hexagonal shield impacts, hyperspace reinforcements, procedural Web Audio SFX, and Live Wallpaper mode.

No build steps, no external textures, no external audio files — every geometry, shader, particle system, and sound effect is generated 100% in code.

---

## Benchmark Results & Official API Cost Comparison

> All costs are calculated using **official standard API pricing** (including cache read/write rates where applicable) based on actual session token logs, even when a model was accessed via a free or promotional tier.

| Folder | Model | Effort | Length | Size | Build Time | Total Tokens | Official Cost | Notes |
| :--- | :--- | :---: | :---: | ---: | ---: | ---: | ---: | :--- |
| [`stargate-ship-wars/`](./stargate-ship-wars/) | **GPT-6.3 Astra** (Pi) | default | 48s (6 shots) | 20 KB | 4.0 min | 553.6K | **$1.88** | Initial rapid prototype |
| [`stargate-ship-wars-codex/`](./stargate-ship-wars-codex/) | **GPT-6.3 Astra** (Codex) | `xhigh` | 90s (9 shots) | 63 KB | 19.4 min | 6.24M | **$7.31** | Clean deterministic `draw(t)`, 11 capital ships, 128 fighters |
| [`stargate-ship-wars-gemini/`](./stargate-ship-wars-gemini/) | **Gemini 4 Neon** | `xhigh` | 90s (9 shots) | 164 KB | 21.8 min | 4.29M | **$3.32** | Visual verification across all 9 shots, clipping-plane hyperspace |
| [`stargate-ship-wars-muse/`](./stargate-ship-wars-muse/) | **Muse Ember 1.1** | `max` | 90s (9 shots) | 84 KB | 39.3 min | 3.90M | **$1.08** | 15+ Chromium visual checks across 3 polish rounds |
| [`stargate-ship-wars-deepseek/`](./stargate-ship-wars-deepseek/) | **DeepSeek V4.1 Flash** (Mistral) | `max` | 90s (9 shots) | 159 KB | 123.2 min | 31.67M | **$1.06** | 20+ Chromium visual checks, 340 debris, spatial Web Audio |
| [`stargate-ship-wars-deepseek-opencode/`](./stargate-ship-wars-deepseek-opencode/) | **DeepSeek V4.1 Flash 1214** (OpenCode) | `high` | 90s (9 shots) | 101 KB | 98.3 min | 18.21M | **$0.49** | 3× BC-304, 5× Ha'tak, 50 fighters; Chromium visual checks & near-camera culling |
| [`stargate-ship-wars-claude/`](./stargate-ship-wars-claude/) | **Claude Opus 5.5** | `xhigh` | 90s (9 shots) | 180 KB | 89.4 min | 23.30M | **$20.06** | 25 timestamps checked; had scratch-vector aliasing & Shot 4/9 bugs |
| [`stargate-ship-wars-claude-fixed/`](./stargate-ship-wars-claude-fixed/) | **Claude Opus 5.5** *(Fixed)* | `xhigh` | 90s (9 shots) | ~185 KB | 145.9 min* | 45.75M* | **$36.11*** | Cumulative (Orig $20.06 + Fix $16.05); all 4 visual/camera bugs fixed |
| [`stargate-ship-wars-glm/`](./stargate-ship-wars-glm/) | **GLM-5.4** | `xhigh` | 90s (9 shots) | 145 KB | 354.2 min | 35.88M | **$15.30** | Numerically verified; had hardware-GPU Bloom `NaN` black tiles |
| [`stargate-ship-wars-glm-fixed/`](./stargate-ship-wars-glm-fixed/) | **GLM-5.4** *(Fixed by GLM 5.3 Flash)* | `max` | 90s (9 shots) | 145 KB | 432.5 min* | 57.61M* | **$16.49*** | Cumulative (Orig $15.30 + Fix $1.19); fixed `pow(neg,2)` & added HDR sanitizer |

*\*Cumulative totals include the original generation plus the dedicated bugfix pass(es).*

---

## How to Run Locally

Every scene is a single self-contained `index.html` using pinned Three.js import maps (CDN). The repository also includes an interactive gallery at the root (`index.html` + `scenes.json`).

```bash
# Clone the repo
git clone https://github.com/GokhanOfficial/stargate-threejs-llm-benchmark.git
cd stargate-threejs-llm-benchmark

# Serve locally (pick any static server)
python3 -m http.server 8080
# or: npx serve .
```

Then open `http://localhost:8080/` in a WebGL2-capable browser to browse all scenes from the gallery, or navigate directly to any scene folder (e.g., `/stargate-ship-wars-codex/`).

### Common Controls (Supported Across Scenes)
- **`M`** — Toggle procedural Web Audio soundscape
- **`Space`** — Pause / Play
- **`C`** — Toggle Auto Director ↔ Free Orbit camera
- **`1`–`9`** — Jump directly to any of the 9 cinematic shots
- **`H`** — Hide / Show HUD (Live Wallpaper mode)

---

## Prompts & Methodology

- Full prompts for the 48s prototype, the 90s 3-act benchmark, and both bugfix passes are documented in [**`PROMPTS.md`**](./PROMPTS.md).
- Structured benchmark metadata (model, effort, token breakdown, official API cost, duration) lives in [**`scenes.json`**](./scenes.json) and powers the root gallery page.

---

## Key Technical Takeaways

1. **Software WebGL (SwiftShader) hides hardware GPU `NaN` bugs:** GLSL `pow(negative, 2.0)` and extreme PointLight intensities (`> 65504` HalfFloat overflow) looked fine in headless Chromium SwiftShader, but produced massive black square blocks on real GPUs through `UnrealBloomPass` mip-chain propagation. A pre-bloom `NaN`/Inf + HDR clamp pass prevents this completely.
2. **Shared scratch vector aliasing is a classic LLM Three.js pitfall:** Reusing a module-level `_v1` vector without `.clone()` / `.copy()` inside projectile pools caused hundreds of thousands of bolt-frames to swing in unison across the screen.
3. **Deterministic time (`draw(t)` / `renderAt(t)`) pays off hugely:** Scenes built as a pure function of time `t` can be scrubbed, visually audited frame-by-frame by agents, and rendered to stutter-free 1080p60 video.
