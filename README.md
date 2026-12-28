# Run.Go

A running tracker for phone and desktop browsers: live distance, pace and time, voice feedback, run history.
No build step and no backend. Settings and history stay in the browser (localStorage).

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest`, `icon-*.png` | Install to the home screen |
| `sw.js` | Offline support |

## Run locally
    python -m http.server 8000
Open http://localhost:8000

## Deploy to Vercel
1. Push these files to the root of a GitHub repository.
2. On https://vercel.com/new, import the repository.
3. Framework Preset: **Other**. Leave the build settings empty. Click **Deploy**.

Later commits to the main branch redeploy automatically.

## Pace and GPS
A Kalman filter smooths position, and the phone's own speed reading is used for pace when available.
Set a target pace on the start screen to get "speed up" / "slow down" cues.

## Music and voice
The default "Run.Go voice" plays recorded words through Web Audio so it can play alongside music.
The "Phone voice" option may pause music. Voice clips were generated with Kokoro TTS (Apache-2.0).

## No sound?
Tap **Test sound** on the start screen. Turn media volume up, and on iPhone turn silent mode off.
If it is still silent, try **loud mode** or **phone voice** (both may pause music).

## Background running
- **Pocket mode** (recommended): black screen, stray touches ignored, GPS keeps working.
- Phones, especially iPhone, can pause GPS and audio when the app is hidden or locked. Guaranteed
  background tracking needs a native app.
