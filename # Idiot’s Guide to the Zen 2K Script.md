# Idiot’s Guide to the Zen 2K Script

Short, simple, and to the point. Follow these steps.

## Quick start
- Load `2kscriptluv.gpc` onto your Cronus Zen.
- In-game, press **L2 + Options** to open the on-device menu.
- Move pages: **L2 + Left/Right**
- Change value: **L2 + Up/Down**
- Exit menu: **Circle**
- Tip: On some sliders, hold **R1** for faster +10/−10 changes.

## Menu pages (1–13)
1. **Auto Green** — Toggle Square-based flick-up (ON/OFF)
2. **Tempo Speed (ms)** — Delay before flick (0–300)
3. **Turbo Shots** — Mode label (Hop Jumper/Turbo Fade). When ON, holding **R2** at trigger flips the flick direction
4. **RS Shooting** — RS hold→release to auto-flick (ON/OFF)
5. **Insta Shot** — One-button timed shot (ON/OFF)
6. **Insta Speed (ms)** — Hold time before the flick in Insta Shot (100–1000) [R1 for ±10]
7. **Insta Tempo (ms)** — Small delay inside Insta Shot (0–300)
8. **Remap Square** — Choose which stick button acts as Square (L3/R3)
9. **Rhythm Shooting** — RS-driven rhythm mode (ON/OFF)
10. **Rhythm Gap (ms)** — Rest between rhythm cycles (0–300)
11. **Rhythm Threshold** — How far you pull RS down to trigger (30–85)
12. **Flick Hold (ms)** — Peak hold at the end of the flick (120–280) [R1 for ±10]
13. **Trigger Cooldown (ms)** — Global guard between triggers (0–200)

## How to use the features
- **Auto Green (Square flick-up)**
  - Hold Square to preload; release Square to flick.
  - If page 3 mode is active, hold **R2** at release to use the reversed flick.
- **RS Shooting**
  - Hold RS while aiming; release after your aim to auto-flick (fires if hold exceeded threshold).
- **Insta Shot**
  - Press **R3** (or **L3** if remapped on page 8) to run a full timed sequence.
- **Rhythm Shooting**
  - Pull RS down past “Rhythm Threshold” to start a cycle.
  - A new cycle starts only after: Flick Hold + Rhythm Gap elapsed, global cooldown elapsed (page 13), and RS returned near center (neutral-return guard).

## Recommended starting values
- Tempo Speed: 50 ms
- Insta Speed: 500 ms
- Insta Tempo: 50 ms
- Rhythm Gap: 120 ms
- Rhythm Threshold: 60
- Flick Hold: 200 ms
- Trigger Cooldown: 120 ms

## Quick fixes
- Double fires? Increase Trigger Cooldown.
- Rhythm too fast? Increase Rhythm Gap or Flick Hold.
- Rhythm won’t retrigger? Let RS return to center first.
- Insta doesn’t fire? Turn it ON (page 5) and use the correct stick button (page 8).
- Menu won’t open? Use **L2 + Options**, then **L2 + Left/Right** to navigate.