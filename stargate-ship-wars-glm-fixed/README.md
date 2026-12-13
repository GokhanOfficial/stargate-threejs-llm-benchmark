# Stargate — Orbital Assault (Three.js live wallpaper)

A self-contained, procedural Three.js scene: a 90-second, 3-act, 9-shot orbital battle over Earth
that loops seamlessly and doubles as a live wallpaper. One file, no build step, no external assets
(only Three.js r170 via CDN import map; every texture, ship and sound is generated in code).

## Run

Open `index.html` over HTTP (ES modules + import maps need a server):

    cd stargate-ship-wars-glm-fixed
    python3 -m http.server 8080
    # http://localhost:8080/

## Controls

| Key | Action |
| --- | --- |
| `M` | Sound on/off (procedural Web Audio, starts on first toggle) |
| `Space` | Pause / play |
| `C` | Auto Director ↔ Free Orbit (drag to orbit, wheel to zoom, `Esc` to return) |
| `1`–`9` | Lock a camera shot (press again to release) |
| `H` | Hide UI (pure wallpaper) |
| `F` | Fullscreen |

The HUD fades out automatically after a few seconds of inactivity.

## URL parameters

`?t=SECONDS` start at a given loop time · `?shot=N` lock a shot · `?ui=0` hide UI · `?q=low` low-quality mode.

## Loop structure

| Shot | Time | Beat |
| --- | --- | --- |
| 1 | 0–10 s | Orbital horizon establish, Ha'tak armada advancing, sun grazing the frame corner |
| 2 | 10–20 s | Hyperspace window tears open, BC-304 Odyssey arrives |
| 3 | 20–30 s | First contact broadside: railguns + Asgard plasma beams |
| 4 | 30–40 s | Trench run along the Daedalus spine with the fighter swarm |
| 5 | 40–50 s | Full fleet panorama |
| 6 | 50–60 s | Under fire: Daedalus bow under staff-cannon barrage, shields rippling |
| 7 | 60–70 s | Counter-barrage, two BC-304s flanking the lead Ha'tak |
| 8 | 70–80 s | Shield collapse, cascading blasts, core detonation |
| 9 | 80–90 s | Hero pull-back over the burning wreck into Shot 1 (seamless) |

Shot 9 ends on exactly Shot 1's start pose, so the loop never cuts.
