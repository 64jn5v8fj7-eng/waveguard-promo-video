# WaveGuard promo review

## Creative calls

- Built the recommended storyline, “The band answers the splash”: a water impact wakes the coral alarm, sound rings answer, the band floats with a feather, dives underwater, then resolves on the family-safe payoff and WaveGuard end card.
- Used the supplied ad for every claim and headline: “Small Band. Big Peace of Mind.”, “Water-triggered alarm”, “Lightweight & comfortable”, “Waterproof design”, “Keep your family safe around water!”, “Dive. Play. Stay Safe.” and “Shop Now”.
- Kept the palette to pool blue, deep pool ink, white, coral hardware and safety yellow on the alarm, LEDs and CTA.
- Vector-built the band from the reference because the attached image itself is not exposed as a file in the project. The loop, orbit marks, coral module, perforated speaker and yellow LED bars are represented in `assets/product.svg`.
- No voiceover: the ad is music and sound effects only. Music is Mixkit’s “Summer’s Here” at 150 BPM; splash, jump and alert effects are lined up to the visible water impact and trigger.

## Checks and measurements

- GitHub Actions completed successfully in 2m 47s. `check` ran before the render; its full report is uploaded with the workflow run, but layout warnings were not hand-triaged in this chat.
- Render completed in 1m 45s: **10.4 MB, 30.000 s, 1080 × 1080, 30 fps, H.264 video + AAC audio**. `ffprobe` verified duration, size, dimensions and codecs.
- Release: https://github.com/64jn5v8fj7-eng/waveguard-promo/releases/tag/waveguard-promo-v1
- No frame-by-frame visual review was run in this chat, and the final audio was not measured with `hyperframes audio`; levels were set from source RMS inspection, not by listening. Mixkit sources: music RMS about 0.19, alarm transient period 0.5 s, water splash transient near 0.2 s, jump-in transient near 0.09 s.
- Motion blur reported 34 movers and 0 failed frames.

## Weakest shot

- The product is a vector illustration, not the actual photographed ad image. If the real product PNG is added to `assets/product.png`, swap the five `<img src="assets/product.svg">` references; all motion and overlays stay the same.
- The alarm motion is represented by sound rings and LED pulses; a real speaker vibration would need separate asset treatment.

## Known tradeoffs

- The film is 30 seconds by request, at the top of the promo range. The payoff starts at 22.4 s and the end card holds for 4 s with the CTA held for about 2.6 s.
- Music starts immediately at 0; the track had strong energy from the first bar, so no quiet intro was used.
- No paid media or external service is required. All media is stored in `assets/`.
