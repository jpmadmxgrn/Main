# Filoplex – "Aaj mood hai" comedy Reel

30 s, 1080×1920, 30 fps, H.264 + AAC, −14 LUFS. Final render: `filoplex-mood-reel.mp4`.

| Time | Scene | What happens |
|------|-------|--------------|
| 0–0.8 s | Hook (blurred still of clip1) | "Jab pati bole 'Aaj mood hai' 😏" / "…wait for it 😂" (text carries to 1.6 s) |
| 0.8–4.5 s | clip1 (from 1.3 s) | Pati bubble, slow push-in, 😏 pop |
| 4.5–8.5 s | clip2 | Patni bubble, floating hearts, DHAK DHAK 💓, whoosh out |
| 8.5–12.5 s | clip3 (from 0.6 s) | Punch-zooms, Lipstick / Gajra / Perfume / Candles stickers, sparkles |
| 12.5–16.5 s | clip4 (from 1.9 s, 0.8× speed) | "Aa jao ji… 💕", pink-gold glow, sparkles |
| 16.5–20.5 s | clip5 (from 1.15 s) | Record scratch, 0.3 s silence, flash + shake, LIVE ● / FILOPLEX tag, 🍿 |
| 20.5–24.5 s | clip6 (from 0.6 s) | Three zooms + red flashes on the dun-dun-DUNNN, WHAT?! 😳, Patni bubble |
| 24.5–30 s | End card | Gold tagline, 24 HOURS FREE TRIAL, no-card stamp, chips, CTA tap, link / WhatsApp / bio |

## Audio
- **Dialogue:** the clips' own audio, kept low (clip3's audio is muted).
- **Music:** generated locally with MusicGen (`facebook/musicgen-small`, seed 7).
  - Romantic track `romantic.mp3`. Prompt: "soft romantic Bollywood instrumental love theme, gentle sitar melody, bansuri flute, warm strings, soft tabla, dreamy and tender, slow 80 bpm". Starts 0.3 s in, so its beats land on the 0.8 s and 8.5 s cuts.
  - Fusion track `fusion.mp3`. Prompt: "upbeat festive Indian fusion pop, punchy dhol and tabla groove, catchy shehnai and sitar hook, modern electronic bass and claps, celebratory, 120 bpm".
  - ⚠️ The MusicGen model weights are licensed **CC-BY-NC 4.0 (non-commercial)**. Replace both tracks with licensed music before any paid or commercial use.
- **Record scratch and dun-dun-DUNNN sting:** synthesized in code for this project, so no third-party licence applies.
- **Other sound effects:** HyperFrames bundled library (Pixabay licence), see `assets/sfx/CREDITS.md`.

## Notes
- Hook background and end-card freeze-frame are ffmpeg-blurred stills (`assets/img/`). HyperFrames' realtime blur needs WebGL, which this build machine lacked.
- "🏏 Sports" on the end card was requested in the brief; filoplex.com does not list sports explicitly.
