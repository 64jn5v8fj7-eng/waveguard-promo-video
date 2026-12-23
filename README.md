# WaveGuard — Small Band. Big Peace of Mind.

A 30-second, square 1080 × 1080 product promo built in HyperFrames from the supplied WaveGuard ad.

- Five scenes: splash hook, water-triggered alarm, lightweight comfort, underwater proof, family-safe payoff and end card.
- Product and water are vector-built from the reference; fonts are bundled Outfit and Nunito.
- Music and effects are Mixkit free-license tracks: “Summer’s Here”, water splash, jump into water and alert alarm.
- Audio: music at 0.50, opening splash, two alarm bursts on the trigger, and an underwater dive accent.

## Files

- `index.html` — root composition, audio, variables.
- `compositions/scene-hook.html` — 0.0–5.6 s.
- `compositions/scene-alarm.html` — 5.6–11.2 s.
- `compositions/scene-light.html` — 11.2–16.8 s.
- `compositions/scene-waterproof.html` — 16.8–22.4 s.
- `compositions/scene-finale.html` — 22.4–30.0 s.
- `assets/product.svg` — WaveGuard band and coral alarm module.

## Run

```bash
npm install
npx hyperframes preview
npx hyperframes check --json
npx hyperframes render --quality delivery --output renders/waveguard-promo.mp4
```

Pushing to `main` also runs `.github/workflows/render.yml`, which checks, renders, uploads the MP4 artifact and publishes it as a release asset.

Public film: https://github.com/64jn5v8fj7-eng/waveguard-promo-video/releases/tag/waveguard-promo-v1
