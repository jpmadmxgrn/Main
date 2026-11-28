# Filoplex – "Ab ghar door nahi" Reel

22 s, 1080×1920, 30 fps. Instagram Reels / TikTok / Facebook Stories. Final render: `filoplex-desi-reel.mp4`, loudness −14 LUFS.

## Scenes (cut on the music beat)
| # | Time | Background | Beat |
|---|------|------------|------|
| 1 | 0–3.1 s | Toronto City Hall at dusk, falling snow | Maa's chat, "Ghar ki yaad aati hai?" |
| 2 | 3.1–7.2 s | Cricket ground under floodlights | Cricket / Bollywood / Serials / News chips |
| 3 | 7.2–10.8 s | Marigolds and rose petals | Glowing TV, LIVE, HD · 4K, FILOPLEX reveal |
| 4 | 10.8–13.8 s | Two cups of chai | "Watch it together", device taps |
| 5 | 13.8–17.4 s | Designed navy and gold | 24 HRS FREE, countdown, poll, no-card stamp |
| 6 | 17.4–22 s | Rangoli with diyas | "Ab ghar door nahi", Start Your Free Trial, CTA, logo |

## Media and licences
- **Photos:** WordPress Photo Directory (pd.w.org), all **CC0**. No attribution needed.
  - s1: Toronto City Hall at night: https://pd.w.org/2025/08/2668968c75692fb1.17308830-1536x2048.jpg
  - s2: Cricket turf under lights: https://pd.w.org/2026/04/73569d3f382976f16.05248558-2048x1536.jpeg
  - s3: Marigolds and rose petals: https://pd.w.org/2026/10/6566ac09ea63635f9.99712926-2048x2048.jpg
  - s4: Clay cups of chai: https://pd.w.org/2026/11/2566aeb20bb244ac2.25870890-2048x1542.jpg
  - s6: Rangoli with diyas: https://pd.w.org/2023/11/186654e180cef05e1.98088789-1536x2048.jpg
- **Voiceover:** HyperFrames local TTS (Kokoro-82M, voice `hf_alpha`). Hindi lines are voiced from Devanagari text. The brand is spelled "Fillo-plex" in the voice script so it is pronounced correctly.
- **Music:** generated locally with MusicGen (`facebook/musicgen-small`), seed 7. Prompt: "upbeat festive Indian fusion pop, energetic dhol and tabla groove, catchy sitar and flute melody, modern electronic bass and claps, bright and joyful, 118 bpm, no vocals". Check MusicGen's model licence (CC-BY-NC 4.0 weights) before commercial use.
- **Sound effects:** HyperFrames bundled library (Pixabay licence), see `assets/sfx/CREDITS.md`.
- **Light leak:** adapted from the HyperFrames registry block `organic-light-leak-overlay`.

## Rebuild
```bash
npx hyperframes check
npx hyperframes render --quality delivery -o raw.mp4
```
Then apply ffmpeg `loudnorm` to −14 LUFS, as was done for the delivered file.
