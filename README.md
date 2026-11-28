# Paper Story

A **45-second tactile paper-cutout animation** built entirely in code — zero external assets.

## Look & Sound

- Warm kraft + muted greens + soft ochres (kraft paper texture)
- Hand-drawn silhouettes: curious child, weathered tree, open book
- Organic **paper-tear** sound on first rip, page-turn sounds, resonant chime at end
- Calm, inviting voiceover: *"What if the stories we tell… were already waiting in the folds of the world?"*

## How to Run

```bash
open /root/outbox/paper-story.html   # live preview in browser
# click to start audio (browsers require user gesture)
```

The page auto-plays when you click, and writes `<out>.cues.json` plus a muxed WAV/SRC.

## Files

- `paper-story.html` — full self-contained canvas animation (draws every frame)
- `README.md` — this file

## Build

Render to MP4 with Node:

```bash
cd /root/.config/opencode/skills/javascript-animation && node scripts/render.mjs paper-story.html out.mp4 --stills 0,150,300  # stills
node scripts/render.mjs paper-story.html                   # full MP4 (H.264)
```

## License

MIT
