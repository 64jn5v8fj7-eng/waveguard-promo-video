# WaveGuard promo review

## Creative calls

- Built the recommended storyline, “The band answers the splash”: a water impact wakes the coral alarm, sound rings answer, the band floats with a feather, dives underwater, then resolves on the family-safe payoff and WaveGuard end card.
- Used the supplied ad for every claim and headline: “Small Band. Big Peace of Mind.”, “Water-triggered alarm”, “Lightweight & comfortable”, “Waterproof design”, “Keep your family safe around water!”, “Dive. Play. Stay Safe.” and “Shop Now”.
- Kept the palette to pool blue, deep pool ink, white, coral hardware and safety yellow on the alarm, LEDs and CTA.
- Vector-built the band from the reference because the attached image itself is not exposed as a file in the project. The loop, orbit marks, coral module, perforated speaker and yellow LED bars are represented in `assets/product.svg`.
- No voiceover: the ad is music and sound effects only. Music is Mixkit’s “Summer’s Here” at 150 BPM; splash, jump and alert effects are lined up to the visible water impact and trigger.

## Checks and measurements

- Not yet linted, snapshotted, or rendered in this chat: FreeMilk has no terminal, so the pinned HyperFrames CLI runs in GitHub Actions on push.
- Audio levels were set by source RMS inspection, not by listening. Mixkit sources: music RMS about 0.19, alarm transient period 0.5 s, water splash transient near 0.2 s, jump-in transient near 0.09 s.
- The workflow runs `check`, then renders 1080 × 1080 at 30 fps for 30 seconds with delivery quality, verifies with `ffprobe`, uploads the MP4 artifact and publishes it as a release asset.

## Weakest shot

- The product is a vector illustration, not the actual photographed ad image. If the real product PNG is added to `assets/product.png`, swap the five `<img src="assets/product.svg">` references; all motion and overlays stay the same.
- The alarm motion is represented by sound rings and LED pulses; a real speaker vibration would need separate asset treatment.

## Known tradeoffs

- The film is 30 seconds by request, at the top of the promo range. The payoff starts at 22.4 s and the end card holds for 4 s with the CTA held for about 2.6 s.
- Music starts immediately at 0; the track had strong energy from the first bar, so no quiet intro was used.
- No paid media or external service is required. All media is stored in `assets/`.
