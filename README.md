# Stillpoint

Functional music for your mind. A single-page ambient generator that builds procedural soundscapes with binaural beats and amplitude modulation to nudge you toward a target brainwave state.

**Live site:** https://hrishikeshpujari.github.io/stillpoint/

## Modes

| Mode     | Target wave | Frequency | Use for |
|----------|-------------|-----------|---------|
| Focus    | Beta        | ~16 Hz    | Deep work, writing, coding |
| Relax    | Alpha       | ~10 Hz    | Wind down, light reading |
| Sleep    | Delta       | ~2–4 Hz   | Falling asleep |
| Meditate | Theta       | ~6 Hz     | Meditation, daydreaming |

## How it works

- **Binaural beats** — slightly different frequencies in each ear; your brain perceives the *difference* and tends to entrain to it (frequency-following response). Needs headphones.
- **Amplitude modulation** — pulses the music's volume at the target frequency. Works without headphones.
- **Procedural pads + filtered noise** — generated live with the Web Audio API, so each session is unique and the file stays small.

Headphones make a real difference for the binaural component; modulation still does its thing on speakers.

## Using it

Just open the site and pick a mode. No API key, no signup, nothing stored on a server. Volume slider on the player.

## Running locally

Single static HTML file, no build step:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

Or open `index.html` directly — though some browsers throttle `AudioContext` until you interact with the page first, so click somewhere before judging the sound.

## Tech

- Vanilla HTML / CSS / JS
- Web Audio API (oscillators, filters, LFOs, noise buffers) for the entire audio chain
- No dependencies, no external audio assets

## Deploy

Published via GitHub Pages from the `main` branch root. Pushing to `main` republishes the site.
