# sinausaiki onboarding

A static, animated four-scene onboarding for sinausaiki ("study now"): Splash, Welcome, Meet Saki, and Before the first question.

- `index.html` holds all the markup, styles and script. There is no build step.
- `assets/` holds Saki's animations as WebP.

Run it locally with `python3 -m http.server` and open http://localhost:8000. Opening the file directly will not work, because browsers block loading the animations from `file://`.
