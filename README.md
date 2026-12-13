# Stint

A Formula 1–themed focus timer built around long, 90-minute work blocks ("stints"), with engine sounds synthesized live in the browser.

**Live site:** https://thanmayroobanathans.github.io/stint/

## Getting started

Open `index.html` in a modern browser, or use the live site. There is no build step, no dependency and no audio file: everything runs from the single page. Keep the tab open while a stint is running. On iPhone, switch off silent mode to hear the audio.

Pushes to `main` are published to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml`.

## Features

- **Stints and breaks.** Defaults of 90 minutes of focus, a 20-minute short break and a 30-minute long break every 3 stints; all are adjustable.
- **Start lights.** An optional five-light "lights out" sequence starts each stint.
- **Engine soundtrack**, generated with the Web Audio API:

  | Sound | Character |
  |---|---|
  | Hybrid V6 | Onboard lap with turbo whine (default) |
  | V10 Scream | Old-school 18,000 rpm howl |
  | Grandstand | Cars flying past, with crowd |
  | Garage | Warm-up idle and throttle blips |
  | Pure Car Sounds | Real onboards and flybys through an embedded Spotify player |

  Volume and mute controls are included, and the engine can optionally keep running during breaks.
- **Today's stints.** A log of completed stints, with the current task name.
- **Pit wall photo.** Set your own motivating picture with a caption.
- **Break tips** such as standing up and walking, and vibration on supported devices.

Settings, the daily log and the photo are stored in the browser's `localStorage`.
