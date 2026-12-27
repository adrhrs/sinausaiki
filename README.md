# sinausaiki onboarding

A static, animated four-scene onboarding for sinausaiki ("study now"): Splash, Welcome, Meet Saki, and Before the first question.

- `index.html` holds all the markup, styles and script. There is no build step.
- `assets/` holds Saki's animations as WebP and every sound in one file, `sounds.mp3`.

Sound is on by default. Most browsers keep a page silent until the first tap or key press, so the first splash may play without sound.

Run it locally with `python3 -m http.server` and open http://localhost:8000. Opening the file directly will not work, because browsers block loading the animations from `file://`.
