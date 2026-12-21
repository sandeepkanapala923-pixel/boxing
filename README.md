# Boxing Coach — Android-ready PWA

This is a mobile-first, offline-first web app. It includes:
- Continuous and combination-by-combination coaching modes
- Slow, normal and fast spoken cues
- Voice commands: Jab, Cross, Jab-Cross, Pause and Resume (browser support dependent)
- Head and body punch library with static illustrations
- Random combinations using techniques introduced by the current program day
- 30-day progression and 30-minute session timer
- Local progress storage and JSON backup export
- Optional YouTube demonstration search can be added via the user's browser search; core app is offline

## Install on Android
A Progressive Web App must be served from HTTPS (or localhost) for installation and offline caching. Do not just open `index.html` from Downloads if you want install/offline app behavior.

1. Upload the contents of this folder to a static HTTPS host (for example GitHub Pages or Netlify).
2. Open the resulting HTTPS address in Chrome on your Android phone.
3. Tap Chrome's ⋮ menu → **Install app** (or **Add to Home screen**).
4. Launch Boxing Coach from your home screen. Open it once while online so its files are cached; then the core app can be used offline.

## Notes / limitations
- Voice recognition uses the Android browser's SpeechRecognition implementation. Availability and offline recognition are controlled by the browser/device and may require internet. The on-screen controls and timer work offline.
- Spoken coaching uses the device's speech synthesis voices; available voices vary by phone.
- Progress is saved in the browser's local storage on this device. Export a JSON backup before clearing browser data.
- This is a beginner practice aid, not a substitute for a boxing coach. Start gently, prioritize form and stop if you feel pain, dizziness or unusual shortness of breath.
