# Egg Hatcher - Pomodoro Timer

Single-file web app (`index.html`) deployed to GitHub Pages.

## What it does
Users pick a fantasy animal (Dragon, Unicorn, Mermaid, Phoenix), choose a pomodoro duration, and "hatch" the egg by staying focused. The egg cracks at 20%, 45%, 65%, 85% progress with SVG crack lines on the egg surface. Sparkles appear near the end. Success = confetti + animal emoji + cheerful sound. Cancel = broken egg + sad message. 5-minute break timer offered after success.

## Design
- Bright candy color palette (pink, lavender, green, gold, blue) inspired by 3D character app UI
- Card background changes to the selected animal's color theme
- Dark starfield background with twinkling stars and shooting stars
- Pill-shaped buttons, Nunito font, smooth fade transitions
- Custom magic wand cursor with sparkle trail (canvas-based)
- Web Audio API for sounds (no external files)
- 3-second demo timer option for quick testing

## Deployment
- GitHub Pages: https://anyatrang-crypto.github.io/egg-hatcher/
- Auto-deploys on push to `main` via `.github/workflows/deploy.yml`
