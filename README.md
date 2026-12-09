# Free Fire Sensitivity Calculator

A real, functional sensitivity calculator that generates high-precision
in-game sensitivity settings for Free Fire based on your device and
playstyle. Everything is computed client-side with a transparent,
deterministic algorithm — no fake randomness, no API calls, no telemetry.

## Features

- **Device-aware scaling** — accounts for screen size, resolution,
  refresh rate, and touch sampling rate.
- **Playstyle modifiers** — role (rusher/sniper/support/IGL), preferred
  range, aggression level, skill level, aim style (flick/tracking), and
  finger setup.
- **7 in-game categories** — General, Red Dot, 2×, 4×, Sniper Scope,
  Free Look, Fire Button.
- **Clamped to Free Fire bounds** (0–200) with integer output.
- **Copy-to-clipboard** and reset.
- Zero dependencies. Pure HTML/CSS/JS.

## How the math works

The engine (`sensitivity-engine.js`) works in three stages:

1. **Base sensitivity** — derived from a master coefficient that multiplies
   four device factors:
   - Resolution factor (HD → 2K+)
   - Refresh-rate factor
   - Touch-sampling factor
   - Screen-size factor (larger screens → slightly lower base)

2. **Playstyle modifiers** — per-category multipliers for role, range,
   aggression, skill, aim style, and finger count.

3. **Clamp & round** — each value is clamped to `[0, 200]` and rounded to
   an integer, matching what the in-game slider accepts.

## Run locally

Just open `index.html` in a browser — no build step required.

Or serve it:

```bash
python3 -m http.server 8000
# open http://localhost:8000
