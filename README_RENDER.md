# Noah ("Because I've Already Lived Tomorrow") — 3D Remotion Project

This is a **true 3D Three.js + Remotion** project built on **animated-shorts-kit v3**.

## Included in `code/`
- `src/videos/05_noah_tomorrow/` — full 3D Roblox scene wiring:
  - `mouth.ts` — 30 fps lip-sync envelope generated from your voice-over
  - `timeline.ts` — exact synced phrase/word timings (1 word per caption)
  - `stage.ts` — 3D `<Roblox>` characters with speaker-only lip sync (`talkAt`), walk cycles, and expressions
  - `takes.ts` — cinematic camera cuts & push-ins across every story beat
  - `look.ts` — bright day (`rbxsoft`) + dark mystery mood curve
  - `set.tsx` — connects the 3D Suburb town, cars, 45° key light + rim light, and audio
- `public/05_noah_tomorrow/voice.wav` — your processed Roblox-style voice-over (`pitch ×1.36, speed ×1.25`, 99.8 s)
- `public/05_noah_tomorrow/references/` — all your school, hallway (with matching blue floor stripes!), abandoned building, destroyed town, and character sheet references for building custom interiors/skins.

## How to Render the True 3D 1080×1920 MP4
1. Unzip this folder on a **Mac or Windows computer** with **Node.js (LTS)** and **ffmpeg** installed.
2. Open a terminal inside `code/` and run:
   ```bash
   npm install
   VIDEO=05_noah_tomorrow npx remotion render src/index.ts Video out/noah_tomorrow_3d.mp4
   ```
   *(Or on Mac, double-click `code/render.command` and choose `05_noah_tomorrow`.)*
3. For a fast test first, render the Preview composition (`540×960`):
   ```bash
   VIDEO=05_noah_tomorrow npx remotion render src/index.ts Preview out/noah_preview_3d.mp4
   ```
